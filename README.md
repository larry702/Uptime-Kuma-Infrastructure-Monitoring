# Uptime Kuma — Independent Infrastructure Monitoring

Home Assistant monitors my smart home. But what monitors Home Assistant when Home Assistant itself stops working?

This project uses Uptime Kuma on a separate physical host to independently check Home Assistant availability, database connectivity and scheduled automation execution.

![Uptime Kuma operational status page](images/status_page_operational.png)

*Figure 1: All three infrastructure monitors operational.*

## The problem

Home Assistant provides extensive device and sensor monitoring, but cannot reliably report its own complete failure. A successful web response also does not necessarily mean that scheduled automations are executing or that the database is accessible.

Three complementary monitors address these gaps without replacing existing monitoring.

## How it works

```mermaid
flowchart TD
    subgraph HA[Home Assistant host — UPS A]
        H[Home Assistant HTTP service]
        D[MariaDB service]
        A[Scheduled heartbeat automation]
        R[REST command]
        A --> R
    end
    subgraph K[Independent Docker host — UPS B]
        subgraph U[Uptime Kuma]
            W[HTTP monitor]
            S[SQL monitor]
            P[Push monitor]
        end
        V[Status page]
        E[SMTP notifications]
        W --> V
        S --> V
        P --> V
        W --> E
        S --> E
        P --> E
    end
    W -->|HTTP GET| H
    S -->|SELECT 1| D
    R -->|Heartbeat every 60 seconds| P
    classDef controller fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef equipment fill:#fef3c7,stroke:#d97706,color:#451a03
    classDef monitor fill:#dcfce7,stroke:#16a34a,color:#14532d
    class W,S,P controller
    class H,D equipment
    class V,E monitor
```

*Figure 2: Independent infrastructure monitoring architecture. Arrows between hosts indicate request initiation.*

Uptime Kuma runs in Docker on a separate physical host with independent UPS protection. It initiates HTTP and SQL checks, while Home Assistant initiates heartbeat transmissions.

| Monitor | What it verifies | Normal interval |
|---|---|---|
| HTTP | Successful Home Assistant web response | 60 seconds |
| SQL | Database connectivity, authentication and query execution | 60 seconds |
| Push | Scheduled heartbeat execution and delivery | 60-second transmission; 180-second tolerance |

The SQL monitor uses a dedicated minimum-privilege account and a lightweight query:

```sql
SELECT 1 AS health_check;
```

No access to Recorder tables is required for this check.

## Heartbeat monitoring

A single unconditional Home Assistant automation sends a heartbeat every minute. Uptime Kuma detects missing heartbeats using a 180-second tolerance. Individual device faults do not deliberately suppress heartbeat transmission.

```mermaid
sequenceDiagram
    participant H as Home Assistant
    participant K as Uptime Kuma
    participant E as Email notifications
    H->>K: Scheduled heartbeat
    H->>K: Next heartbeat (60 seconds later)
    Note over H,K: Heartbeat automation disabled for controlled test
    Note over K: No heartbeat within configured tolerance
    K->>E: DOWN notification
    Note over H,K: Heartbeat automation re-enabled
    H->>K: Next scheduled heartbeat
    K->>E: UP notification
    Note over H,K: Recovery positively established
```

*Figure 3: Heartbeat failure detection and automatic recovery, based on the controlled heartbeat acceptance test.*

In the original controlled test, the missing heartbeat was detected approximately three minutes after disabling the automation. Recovery was observed approximately one minute after re-enabling it. HTTP and SQL monitors remained operational. Both email notifications were received. Timings were recorded to minute precision.

A successful heartbeat is evidence of continued execution, not proof of complete system health.

## Failure detection and recovery

The customised status page uses green, amber and red banners to distinguish monitored availability states.

![Partially degraded service](images/status_page_degraded.png)

*Figure 4: Partial degradation — HTTP and heartbeat monitors report DOWN while database monitoring remains operational.*

![All monitors reporting down](images/status_page_all_down.png)

*Figure 5: Degraded service — all three monitors report DOWN during controlled testing.*

![Recovered infrastructure status](images/status_page_recovered.png)

*Figure 6: Recovery following the partial-degradation test — all monitors return to UP while previous failures remain visible in the history.*

These screenshots illustrate controlled monitoring tests, not evidence of actual production infrastructure outages. Recovery following the all-DOWN test was also confirmed by the operator. Displayed uptime percentages include test activity and are not a production reliability benchmark.

## Understanding monitor states

| HTTP | SQL | Push | Initial investigation |
|---|---|---|---|
| UP | UP | UP | Normal monitored availability |
| UP | DOWN | UP | Database service, authentication or connectivity |
| UP | UP | DOWN | Heartbeat automation, REST command or outbound communication |
| DOWN | UP | DOWN | Home Assistant service or communication failure |
| DOWN | DOWN | DOWN | Shared host, network or power problem |
| DOWN | UP | UP | HTTP endpoint or incoming communication problem |

These are investigation starting points, not definitive root-cause diagnoses.

## Features

| Feature | Purpose |
|---|---|
| Independent monitoring | Detects failures outside Home Assistant's own reporting mechanisms |
| HTTP availability | Verifies application-level web response |
| SQL availability | Verifies authentication and lightweight query execution |
| Scheduled heartbeat | Verifies scheduled execution and outbound communication |
| Dedicated email notifications | Reports DOWN and UP events independently of Home Assistant |
| Positive recovery verification | Requires successful monitoring evidence before declaring recovery |
| Custom status page | Provides a clear visual overview of monitored availability |
| Minimum-privilege SQL account | Avoids unnecessary database access |
| Protected Push URL | Stores the heartbeat URL in Home Assistant secrets |
| Targeted Recorder exclusion | Avoids duplicating routine heartbeat state history |
| Minimal HA configuration | Requires one automation and one REST command, with no new sensors or helpers |

## 🎨 Custom Status Page CSS

The Uptime Kuma status page featured in this project uses a
custom CSS stylesheet designed to improve readability, visual
contrast and the recognition of infrastructure monitoring states.

### Key features

- Dark background with contrasting monitor cards.
- Larger, more readable titles and monitor names.
- Enhanced heartbeat bars and uptime percentage badges.
- Dynamic status-dependent banner colours.
- Improved description, footer and refresh information.
- Subtle card and monitor row hover effects.

### Status-dependent colours

| Colour | Monitoring state | Verification |
| :--- | :--- | :--- |
| 🟢 Green | All monitors operational | Verified |
| 🟠 Amber | Partially degraded service | Verified |
| 🔴 Red | All monitors down | Verified |
| 🔵 Blue | Scheduled maintenance | Not tested |
| ⚪ Grey | Neutral fallback | Observed |

The stylesheet responds to Uptime Kuma's native monitoring
states. It does not modify monitoring logic, availability
calculations, check intervals or notifications.

### Download and installation

| Resource | Description |
| :--- | :--- |
| [Custom CSS v05](css/uptime_kuma_status_page_v05.css) | Complete, ready-to-use stylesheet |
| [Installation and Customisation Guide](css/README.md) | Step-by-step installation, CSS explanations, compatibility, verification and rollback instructions |

**Tested Uptime Kuma version:** 2.5.6

The stylesheet is installed directly into the **Custom CSS**
field within the Uptime Kuma status page editor.

No Docker restart, Home Assistant configuration changes or
modifications to Uptime Kuma application files are required.

## ⚙️ Home Assistant Heartbeat Implementation

The heartbeat monitor independently verifies that Home Assistant
continues to execute scheduled automations and communicate with
Uptime Kuma.

The implementation requires only one automation and one REST
command. No additional sensors, helpers or custom integrations
are required.

### Key features

- Automatic heartbeat transmission every 60 seconds.
- Missing heartbeat detection after approximately 180 seconds.
- Independent DOWN and UP email notifications.
- Automatic recovery detection.
- Protected Push URL using Home Assistant secrets.
- No dependency on individual device or sensor health.
- Minimal Home Assistant configuration.

### Configuration parameters

| Parameter | Value |
| :--- | :--- |
| Heartbeat transmission interval | 60 seconds |
| Uptime Kuma heartbeat tolerance | 180 seconds |
| REST command timeout | 10 seconds |
| Monitor type | Push |
| Retries | 0 |
| Repeat DOWN notifications | Disabled |
| Automation mode | Single |
| HTTP request method | GET |

### Download and installation

| Resource | Description |
| :--- | :--- |
| [Heartbeat Automation](home_assistant/packages/smart_home_uptime_kuma_heartbeat.yaml) | Scheduled Home Assistant automation |
| [REST Command](home_assistant/rest_command/uptime_kuma_heartbeat.yaml) | HTTP heartbeat transmission |
| [Secrets Example](home_assistant/secrets.example.yaml) | Example protected Push URL configuration |
| [Installation and Configuration Guide](home_assistant/README.md) | Complete installation, configuration, testing and troubleshooting instructions |

The installation guide explains how to:

- Create a Push monitor in Uptime Kuma.
- Obtain the automatically generated Push URL.
- Configure Home Assistant secrets.
- Install the automation and REST command.
- Validate the Home Assistant configuration.
- Verify successful heartbeat transmission.
- Perform controlled failure and recovery tests.

### Security considerations

The Push URL contains a unique token that must be treated
as a credential. Never publish the actual URL or token in
a public repository, screenshot or log file.

Store the URL in Home Assistant's `secrets.yaml` file.
Using secrets prevents accidental disclosure in shared
configuration files but does not encrypt network traffic.

A successful heartbeat demonstrates continued scheduled
execution and communication, not complete system health.

## What you need

- Home Assistant.
- A separate host capable of running Uptime Kuma (this implementation uses Docker on a Synology NAS).
- Network connectivity between both hosts.
- MariaDB, if using the SQL monitor.
- A working SMTP service for email notifications.

Separate UPS protection improves independence but does not eliminate shared network or power dependencies. Keep management and database services restricted to trusted networks. Protect the Push token as a credential; the original local HTTP implementation does not encrypt it in transit.

## Limitations

HTTP monitoring does not verify every automation or integration. SQL monitoring does not verify Recorder writes or database integrity. Heartbeat monitoring does not establish complete component health. Uptime Kuma itself and its notification delivery path remain potential points of failure.

## Project status

| Item | Status |
|---|---|
| Uptime Kuma version at documented commissioning | 2.5.6 |
| Implementation | Operational |
| HTTP, SQL and heartbeat acceptance tests | Passed within tested scope |
| DOWN and UP email verification | Passed for all three monitors |
| Status page CSS | v05 |
| Green, amber and red banners | Verified |
| Scheduled maintenance banner | Not verified |
| Public engineering documentation | In preparation |

## Documentation

Two complementary documents accompany this project.

### Illustrated Technical Manual — P01

A 31-page illustrated, step-by-step guide covering:

- System architecture and deployment
- HTTP, SQL and heartbeat monitoring
- Independent email notifications
- Custom status page configuration
- Commissioning and acceptance testing
- Troubleshooting, backup and recovery
- Security and operational limitations

[Read the Illustrated Technical Manual (PDF)](documentation/Uptime_Kuma_Illustrated_Technical_Manual_P01.pdf)

### Engineering Record — v01

The technical evidence behind the project, including design
decisions, controlled failure testing, recovery verification
and documented limitations.

[Read the Engineering Record (Markdown)](documentation/Uptime_Kuma_Engineering_Record.md)

## Feedback

Suggestions and contributions are welcome. Please open an issue.
