# Architecture

```mermaid
flowchart LR
    A[Linux endpoint<br/>Wazuh agent] -->|agent status and security events| M[Wazuh manager]
    M --> I[Wazuh indexer]
    I --> D[Wazuh dashboard]
    P[Lab policy files] -->|FIM detects changes| A
    T[Isolated validation steps] -->|stop/start agent or edit fixture| A
```

The Wazuh single-node stack runs the manager, indexer, and dashboard. A separate Linux endpoint runs the agent and a dedicated directory containing synthetic policy files.

The project observes two different signals:

1. **Agent connectivity:** The manager's agent inventory changes between active and disconnected when the endpoint agent is stopped and restarted.
2. **File integrity:** Wazuh FIM reports creation or modification of files under the monitored lab policy directory.

These are not equivalent to detecting every kind of missing log. The lab does not claim to detect selective event loss while an agent remains connected. A production telemetry-gap detector would need an independent heartbeat or source-specific freshness check.
