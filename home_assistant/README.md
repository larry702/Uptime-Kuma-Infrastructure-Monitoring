# Uptime Kuma — Home Assistant Heartbeat Implementation

**Revision:** v01 (public edition)  
**Documented Uptime Kuma version:** 2.5.6

## 1. Purpose

An independent Push monitor checks whether Home Assistant continues to execute a scheduled automation and deliver an HTTP request. This does not establish complete system health. The automation deliberately has no device-health conditions.

## 2. Create the Push monitor

1. Sign in to Uptime Kuma as an administrator and select **Add New Monitor**.
2. Select **Push** as the monitor type and enter the following settings.

| Setting | Value |
|---|---|
| Friendly Name | Heartbeat |
| Heartbeat Interval | 180 seconds |
| Retries | 0 |
| Resend Notification | 0 (disabled) |
| Upside Down Mode | Disabled |
| Monitor Group | Home Assistant (optional) |
| Notifications | Enable your configured heartbeat email notification |

3. Save the monitor and open its edit page if necessary.
4. Locate **Push URL** and use its copy button. Uptime Kuma generates the token; do not invent one manually.
5. Ensure the URL uses a host and port reachable from Home Assistant. If needed, replace only the origin with the correct reachable Uptime Kuma origin, retaining the generated path and token.

The monitor may initially report DOWN until the first heartbeat arrives. Add it to your status page if desired.

## 3. Protect the Push URL

Open your existing `/config/secrets.yaml` and add a single entry using the complete generated URL. The following is deliberately non-working:

```yaml
uptime_kuma_heartbeat_url: "http://kuma.example.invalid:3001/api/push/REPLACE_WITH_TOKEN?status=up&msg=OK&ping="
```

See [secrets.example.yaml](secrets.example.yaml). Do not replace your entire secrets file. If copying from a generated JavaScript example, copy only the URL, not the variable declaration or semicolon. The empty `ping` parameter is intentional; no latency is reported.

The token is a credential: someone with the URL and network access could submit false heartbeats. Never publish it. If exposed, use **Reset Token** in the monitor editor, save as needed, update the secret and reload/restart Home Assistant before retesting. Secrets reduce accidental disclosure but do not encrypt HTTP traffic. Use HTTPS where supported and restrict access to trusted networks.

## 4. Install the YAML files

Download the two files using GitHub's Raw view:

| File | Destination |
|---|---|
| [Heartbeat package](packages/smart_home_uptime_kuma_heartbeat.yaml) | `/config/packages/smart_home_uptime_kuma_heartbeat.yaml` |
| [REST command](rest_command/uptime_kuma_heartbeat.yaml) | `/config/rest_command/uptime_kuma_heartbeat.yaml` |

Create the directories if absent. Back up your existing configuration first.

For a new directory-based setup, the relevant entries in `/config/configuration.yaml` are:

```yaml
homeassistant:
  packages: !include_dir_named packages/

rest_command: !include_dir_merge_named rest_command/
```

Merge these into existing configuration; never duplicate the `homeassistant:` or `rest_command:` keys. If packages or REST commands already use another include structure, integrate the files into that structure instead. The REST command file is a named mapping, not a list; do not put it in the `rest:` integration directory. Do not install a second copy of the automation.

## 5. Validate and start

Use Home Assistant **Developer tools → YAML → Check configuration**. Resolve errors before restarting Home Assistant. After restart, confirm the automation **Uptime Kuma - Home Assistant Heartbeat** exists and is enabled. In **Developer tools → Actions**, run:

```yaml
action: rest_command.uptime_kuma_heartbeat
```

Confirm the Push monitor reports UP. Then observe automatic heartbeats for several minutes without manually calling the action.

## 6. Understand the timings

| Timing | Purpose |
|---|---|
| 60 seconds | Automation executes at second zero of each minute |
| 10 seconds | Maximum REST request wait |
| 180 seconds | Uptime Kuma missing-heartbeat tolerance |

The REST timeout does not set the monitor's DOWN threshold. The automation uses `mode: single` and has no conditions. The Push monitor evaluates missing arrivals independently.

## 7. Controlled acceptance test

Use a disposable test monitor where practical. If testing a live monitor, notify affected users and restore the automation promptly.

1. Confirm automatic heartbeats and the UP state.
2. Disable only the heartbeat automation. Do not stop Home Assistant or its database.
3. Wait for the missing-heartbeat tolerance to expire. Confirm DOWN and receipt of the configured email notification.
4. Re-enable the automation and wait for its next scheduled execution.
5. Confirm UP and receipt of the recovery email.

The original controlled test detected failure approximately three minutes after disabling the automation and recovery approximately one minute after enabling it. HTTP and SQL monitors remained UP. Actual timing depends on the last heartbeat and monitor scheduling. These are controlled test results, not production outage evidence.

![Operational status page](../images/status_page_operational.png)

## 8. Troubleshooting

| Symptom | Check |
|---|---|
| REST action not found | Include structure, configuration validation and restart |
| Missing secret error | Secret key spelling and correct secrets file |
| REST request fails | Reachability, port, URL, token and TLS settings |
| Manual action works but scheduled heartbeat fails | Automation enabled, traces and trigger execution |
| Monitor remains DOWN | Correct Push URL, last received heartbeat and monitor settings |
| No email | Notification enabled for this monitor and SMTP delivery working |

Avoid sharing traces or logs containing the real URL.

## 9. Optional Recorder exclusion

To reduce routine automation state history, optionally merge the following entity into your existing Recorder exclusion list. Confirm the actual entity ID first. Do not replace existing Recorder settings.

```yaml
recorder:
  exclude:
    entities:
      - automation.uptime_kuma_home_assistant_heartbeat
```

This is optional and does not affect heartbeat execution. It reduces retained state history for this automation.

## 10. Rollback and verification scope

Disable the automation and pause or remove the corresponding Push monitor to avoid misleading alerts. Remove the two YAML files and the dedicated secret entry if no longer needed. Retain shared include statements used by other configurations. Validate and restart Home Assistant.

The automation and REST command logic reproduce the documented operational baseline. Public comments and placeholder URL are new; a fresh installation of this public package has not been tested. The configuration include example must be adapted to the reader's existing setup.

[Return to project README](../README.md)
