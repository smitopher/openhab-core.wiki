> **AI-drafted:** Claude wrote this page from my decisions and test results, and I reviewed it.

These examples exercise the alpha after the [Alpha Setup](Secrets-Alpha-Setup).
They use the default settings of the OpenBao add-on: KV version 2 at `secret/`, the prefix `openhab`, and the Transit key `openhab`.
Run the `bao` commands with an administrator token, as the setup page describes.

Use test values only.

## Secrets in OpenBao

openHAB reads the secrets under `secret/openhab/`. A secret holds fields with names:

```bash
bao kv put -mount=secret openhab/router value=correct-horse
bao kv put -mount=secret openhab/home/mqtt username=openhab password=correct-horse
bao kv get -mount=secret openhab/home/mqtt
```

| Reference                              | Reads                                                   |
| -------------------------------------- | ------------------------------------------------------- |
| `${SECRET:router}`                     | the field `value` of `secret/openhab/router`            |
| `${SECRET:router#password}`            | the field `password` of `secret/openhab/router`         |
| `${SECRET:openbao/router}`             | the same as `${SECRET:router}`, with the provider named |
| `${SECRET:openbao/home/mqtt#password}` | the field `password` of `secret/openhab/home/mqtt`      |

The text before the first `/` is the provider id. A name with a `/` therefore needs the provider id: `${SECRET:home/mqtt}` looks for a provider named `home`.

## Things With References

Put these lines in `conf/things/examples.things`. The hash is the SHA-256 of `correct-horse`.

```java
Thing secretstest:check:plain "Default field" [ secret="${SECRET:router}", expectedSha256="9dca666eb54730714630d1519264a7bf1eeaad00b8f2edc90d3ecbfad928d163" ]
Thing secretstest:check:nested "Nested path" [ secret="${SECRET:openbao/home/mqtt#password}", expectedSha256="9dca666eb54730714630d1519264a7bf1eeaad00b8f2edc90d3ecbfad928d163" ]
Thing secretstest:check:missing "Missing secret" [ secret="${SECRET:openbao/home/garage#password}", expectedSha256="9dca666eb54730714630d1519264a7bf1eeaad00b8f2edc90d3ecbfad928d163" ]
```

- `plain` and `nested` go `ONLINE`.
- `missing` stays `UNINITIALIZED` with `HANDLER_CONFIGURATION_PENDING` and the reason `NOT_FOUND`. Run `bao kv put -mount=secret openhab/home/garage password=correct-horse`, and it goes `ONLINE` within seconds, without a restart.

A reference works in the configuration of any binding that reads its settings with `getConfig()`, for example the password of an MQTT broker:

```java
Bridge mqtt:broker:home "Broker" [ host="broker.example.net", secure=true, username="openhab", password="${SECRET:openbao/home/mqtt#password}" ]
```

The alpha tests used only the test binding. A real binding is a useful test, so please report the result.

## Encrypted Values

An `${ENCRYPTED:}` value stays in the configuration, and only OpenBao can decrypt it.
The context is the UID of the Thing or channel, a `/` and the parameter name.
Encrypt a value for the parameter `secret` of the Thing `secretstest:check:enc`:

```bash
read -rs VALUE
bao write -field=ciphertext transit/encrypt/openhab \
  plaintext="$(printf %s "$VALUE" | base64)" \
  context="$(printf %s 'secretstest:check:enc/secret' | base64)"
```

Put the result into the configuration with the provider id `openbao/`:

```java
Thing secretstest:check:enc "Encrypted" [ secret="${ENCRYPTED:openbao/vault:v1:…}", expectedSha256="9dca666eb54730714630d1519264a7bf1eeaad00b8f2edc90d3ecbfad928d163" ]
```

- **A copy fails.** Copy the same value into `secretstest:check:copy`. That Thing waits with `DECRYPTION_FAILED`, because its context is different.
- **Channel configuration.** For a channel parameter, the context uses the channel UID, for example `secretstest:check:enc:channelCheck/secret`.
- **Encrypt-only access.** A person or a CI job that only creates values needs only this policy. It cannot decrypt anything:

  ```hcl
  path "transit/encrypt/openhab" {
    capabilities = ["update"]
  }
  ```

- **Key rotation.** `bao write -f transit/keys/openhab/rotate` adds a key version. Old values still decrypt. `bao write -field=ciphertext transit/rewrap/openhab ciphertext='vault:v1:…' context=…` moves a value to the new version, and the plaintext never shows.

## Watch the Things

In the Karaf console of the alpha (`ssh -p 8102 openhab@localhost`):

```text
openhab:things list
```

A held Thing shows `UNINITIALIZED (HANDLER_CONFIGURATION_PENDING)`, and the description names the parameter, the reference and the reason.
The REST API shows the same in `statusInfo`:

```bash
curl -s -H "Authorization: Bearer $OH_TOKEN" http://localhost:8081/rest/things/secretstest:check:missing | jq .statusInfo
```

Create the API token in the Main UI under your profile, and keep it in a variable, not in a file.

## An OpenBao Outage

Seal OpenBao, and restart openHAB:

```bash
bao operator seal
sudo systemctl restart openhab-test
```

The Things wait with `UNAVAILABLE`, not `NOT_FOUND`, because an outage is not a missing secret.
Unseal OpenBao again. The dev server of the setup page writes its unseal key to `/var/lib/bao-dev/server.log`:

```bash
bao operator unseal "$(sudo sed -n 's/.*Unseal Key: //p' /var/lib/bao-dev/server.log | tail -n 1)"
```

The Things go `ONLINE` within about a minute.

## Saving Keeps the Reference

1. Create a `secretstest:check` Thing in the Main UI with `secret` set to `${SECRET:router}`.
1. Link a Switch item to its channel `save`, and send `ON`.
1. Open the code tab of the Thing. `lastSaved` has a time, and `secret` still holds the reference.
1. Check that the value reached no file:

   ```bash
   sudo grep -rl correct-horse /opt/openhab-test/userdata --exclude-dir=logs --exclude-dir=cache --exclude-dir=tmp
   ```

   The command prints nothing.

## The Service Registry

In the Karaf console:

```text
service:list org.openhab.core.secrets.SecretProvider
```

The OpenBao provider shows only `service.id`, `service.bundleid` and `service.scope`.
Its settings, such as the URL, the role ID and a wrapping token, are not service properties.

## What Fails on Purpose

| Example                                      | Result                                                              |
| -------------------------------------------- | ------------------------------------------------------------------- |
| `${SECRET:home/mqtt#password}`               | `UNKNOWN_PROVIDER`: `home` is read as the provider id.              |
| `${SECRET:openbao/my secret}`                | `NOT_FOUND`: a space is not allowed in a name.                      |
| `${ENCRYPTED:vault:v1:…}` without `openbao/` | The value fails, because it names no provider.                      |
| A credential sealed with `--with-key=host`   | `UNAVAILABLE`: core refuses a credential that a file also protects. |
