Gateway 3.0 changes the format of the audit log and session recording log lines. The config file and the Helm values file are unchanged.

> [!IMPORTANT]
> The migration below applies only if you parse, filter, route or alert on audit log or session recording lines, for example by `logger`, `message` or `levelname`.

## What changed

- Audit and session recording lines follow a new schema, shared by every protocol. See [Audit Logs](Audit-Logs#before-gateway-300) and [Session Recordings](Session-Recordings#before-gateway-300) for the fields to update.
- `logger` is renamed `category`, so a pipeline that selects session recordings with `logger == "session_recording"` has to select `category == "session_recording"` instead.
- Audit lines no longer have `levelname` or a free-text `message`. Each line has an `event`, such as `http.request` or `ssh.connect`, and a failure carries an `error` code.
- `version` is the log schema version, `"1"`, instead of the Gateway build version.
- Timestamps are in UTC in every log, including the system log.

## Default key types

When the key type or size is not set, the Gateway now generates ECDSA P-384 or RSA 3072 keys, and the SSH Gateway key defaults to ECDSA instead of Ed25519. If a Vault role, a Google Cloud CA pool or an upstream `sshd` restricts key types, allow these there before you upgrade, or set the key `type` and `bits` explicitly.

## Helm service account

The Helm chart now fails to render when the Gateway's service account resolves to `default`, so the impersonation ClusterRoleBinding never targets the namespace's shared service account. This applies when:

- `serviceAccount.create` is `false` and `serviceAccount.name` is empty or `default`.
- `serviceAccount.name` is `default`, or `fullnameOverride` generates the name `default`.

Set `serviceAccount.name` to a dedicated service account, or set `serviceAccount.create` to `true`.
