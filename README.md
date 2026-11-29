# Wazuh Telemetry Integrity Lab

A small, defensive home lab for observing endpoint reporting health and detecting changes to a monitored security-policy fixture with Wazuh.

This project goes beyond a basic SIEM installation by documenting two different monitoring signals: agent connectivity and file integrity. It also calls out what those signals cannot prove.

## What you'll demonstrate

- Observe an endpoint move between connected and disconnected states in Wazuh.
- Use File Integrity Monitoring (FIM) to detect changes to a dedicated, synthetic policy file.
- Record alert evidence, recovery steps, and the time it takes for status changes to appear.
- Explain the difference between an offline agent and missing events from one source while the agent is still online.

## Architecture

```mermaid
flowchart LR
    A[Linux endpoint<br/>Wazuh agent] --> M[Wazuh manager]
    M --> I[Wazuh indexer]
    I --> D[Wazuh dashboard]
    P[Synthetic policy file] -->|FIM event| A
```

See [the architecture notes](docs/architecture.md) and [validation plan](docs/validation.md).

## Requirements

- A Wazuh single-node deployment: manager, indexer, and dashboard.
- One separate Linux endpoint running the Wazuh agent.
- Docker Engine/Compose for the central stack, plus enough resources for the current Wazuh single-node requirements. The official guide currently lists at least 4 CPU cores, 8 GB RAM, and 50 GB disk for the Docker host; check the guide for updates before installing.
- Network connectivity from the endpoint to the Wazuh manager.

For a small lab, keep the stack private to your local network and do not expose the dashboard or manager API to the public internet.

## Setup

1. Deploy the Wazuh [official Docker single-node stack](https://documentation.wazuh.com/current/deployment-options/docker/wazuh-container.html). Follow the current upstream instructions rather than copying or pinning an outdated compose file into this project.
2. Install and register a Linux agent using the official [Wazuh installation guide](https://documentation.wazuh.com/current/installation-guide/).
3. On the endpoint, create the test directory:

   ```sh
   sudo install -d -m 0755 /etc/wazuh-telemetry-lab/policies
   printf 'allow_external_storage=false\n' | sudo tee /etc/wazuh-telemetry-lab/policies/policy.conf
   ```

4. Add the contents of [`config/agent-syscheck.xml`](config/agent-syscheck.xml) inside the existing `<ossec_config>` element in the endpoint's Wazuh agent configuration (`/var/ossec/etc/ossec.conf` on a typical Linux installation). Do not replace the rest of the existing configuration.
5. Restart the endpoint agent and confirm it appears connected in the Wazuh Agents view.
6. Follow the [validation plan](docs/validation.md) to modify only the synthetic policy fixture and to stop/restart only the lab endpoint agent.

## Detection notes and limitations

- Wazuh FIM reports changes under the explicitly monitored directory. This example does not enable `report_changes`, so it monitors file metadata and integrity without asking Wazuh to include file contents in alerts.
- Agent connectivity is observed through the manager's agent status. Status updates can take time; record the actual delay in your environment instead of assuming an instant alert.
- This lab does **not** claim to detect selective log loss while an agent is connected. Detecting stale data from a particular log source requires a separate freshness/heartbeat check.
- The policy file is synthetic test data. Do not place secrets or real organization policy in the monitored directory or in screenshots.

## References

- [Wazuh Docker deployment](https://documentation.wazuh.com/current/deployment-options/docker/wazuh-container.html)
- [Wazuh File Integrity Monitoring](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html)
- [FIM configuration reference](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/syscheck.html)
- [Monitoring configuration changes with FIM](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/use-cases/monitoring-configuration-changes.html)

## License

No license has been selected yet. Until one is added, all rights are reserved by default.
