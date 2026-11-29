# Validation plan

Run these checks only on the dedicated lab endpoint and Wazuh deployment.

| Scenario | Safe action | Expected evidence |
| --- | --- | --- |
| Baseline | Start the agent and confirm it is connected in the Wazuh Agents view. | Agent is shown as active. |
| Policy-file change | Modify the synthetic `policy.conf` file in the monitored lab directory. | A FIM event identifies the changed path and change type. |
| Telemetry interruption | Stop the Wazuh agent service on the lab endpoint and wait for the manager to mark it disconnected. | Agent status changes to disconnected; note the observed delay. |
| Recovery | Start the agent again and confirm it reconnects. | Agent status returns to active and new events are received. |

Record the Wazuh version, endpoint OS, observed status transition delay, and sanitized screenshots or alert examples in the project README. Do not include credentials, private keys, real policy contents, or unrelated endpoint data.

## Example endpoint commands

The following commands are for a Linux systemd endpoint in the isolated lab:

```sh
sudo systemctl stop wazuh-agent
# Wait for the manager to show the endpoint as disconnected.
sudo systemctl start wazuh-agent
```

Create a synthetic fixture for the FIM test:

```sh
sudo install -d -m 0755 /etc/wazuh-telemetry-lab/policies
printf 'allow_external_storage=false\n' | sudo tee /etc/wazuh-telemetry-lab/policies/policy.conf
```

Then change the fixture's value and confirm the FIM event appears in the dashboard. This file is test data, not a real system policy.
