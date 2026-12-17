The Gateway writes an audit event for every connection, request, and session it proxies. Each event is one JSON line, attributed to the Twingate User, Device, and Resource. Audit logs stay in your environment and are never uploaded to Twingate.

> [!IMPORTANT]
> The schema on this page applies to Gateway 3.0.0 or later. See [Before Gateway 3.0.0](#before-gateway-300) for the older format.

## Audit Log Schema

Every audit event has the fields below.

```json
{
  "ts": "2026-11-25T08:30:00.123Z",
  "category": "audit",
  "event": "pg.connect",
  "version": "1",
  "conn_id": "6dd246be-cfe5-4af0-8f9c-ed9ef85155bc",
  "user": {
    "id": "VXNlcjoxCg==",
    "username": "alex@acme.int",
    "groups": ["OnCall", "Engineering"]
  },
  "device": {
    "id": "RGV2aWNlOjEK"
  },
  "resource": {
    "id": "UmVzb3VyY2U6MQo=",
    "type": "POSTGRESQL",
    "address": "orders-db.acme.int"
  }
}
```

| Field              | Type             | Description                                                                                                                         |
| :----------------- | :--------------- | :---------------------------------------------------------------------------------------------------------------------------------- |
| `ts`               | string           | When the event happened, in UTC, as an ISO 8601 timestamp with milliseconds.                                                        |
| `category`         | string           | `audit`, or `session_recording` for [session recordings](Session-Recordings#session-recording-schema).                              |
| `event`            | string           | The event type, prefixed with its protocol, such as `http.request`, `pg.connect`, or `ssh.connect`.                                 |
| `version`          | string           | The schema version of the event.                                                                                                    |
| `conn_id`          | string           | The ID of the Twingate connection that carried the event. One connection can carry many events, such as several `kubectl` requests. |
| `user.id`          | string           | The Twingate ID of the user.                                                                                                        |
| `user.username`    | string           | The user's Twingate username.                                                                                                       |
| `user.groups`      | array of strings | The names of the user's Twingate Groups.                                                                                            |
| `device.id`        | string           | The Twingate ID of the device the user connected from.                                                                              |
| `resource.id`      | string           | The Twingate ID of the Resource.                                                                                                    |
| `resource.type`    | string           | The resource type: `KUBERNETES`, `WEB_APP`, `POSTGRESQL`, or `SSH`.                                                                 |
| `resource.address` | string           | The Resource's address in Twingate.                                                                                                 |
| `error`            | string           | Present only when the action failed. A label for the reason.                                                                        |

A failed event adds the `error` field and keeps its event name. For example, when the database rejects the sign-in, the event is still `pg.connect`, with `"error": "login_rejected"`. Search for failures by the presence of the `error` field.

In addition to this schema, each event adds protocol-specific fields in an object named after its protocol: `http` for Kubernetes and Web App Resources, `postgresql` for PostgreSQL, and `ssh` for SSH.

## Before Gateway 3.0.0

> [!WARNING]
> Update any log filter or shipper configuration that matches on the fields below when you upgrade to Gateway 3.0.0.

- Use `version` as the schema version, such as `1`, instead of the Gateway release, such as `2.1.0`.
- Use the fields in the [audit log schema](#audit-log-schema) instead of the non-standard fields that Gateways before 3.0.0 write.

For the session recording changes, see [Session Recordings](Session-Recordings#before-gateway-300).
