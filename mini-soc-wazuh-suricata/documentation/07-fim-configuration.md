# 07 --- File Integrity Monitoring (FIM)

## Objective

Monitor a dedicated directory on Ubuntu Desktop so that file creation or
modification can be detected by the Wazuh agent.

## Test directory

``` bash
sudo mkdir -p /opt/soc-test
```

## Configuration concept

The agent's existing `syscheck` configuration must enable FIM and
include the test directory with real-time monitoring. The relevant
example is:

``` xml
<syscheck>
  <disabled>no</disabled>
  <frequency>43200</frequency>
  <directories check_all="yes" realtime="yes">/opt/soc-test</directories>
</syscheck>
```

This is an illustrative fragment, not a complete replacement for the
installed configuration. In the lab, an existing `syscheck` block was
already present, and an additional top-level configuration section was
used. Before changing your file, inspect it and preserve valid existing
settings. Avoid blindly creating duplicate or conflicting entries.

Back up before editing:

``` bash
sudo cp /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.backup
```

## Restart and verify the agent

After configuration changes:

``` bash
sudo systemctl restart wazuh-agent
sudo systemctl is-active wazuh-agent
sudo /var/ossec/bin/wazuh-control status
```

Check FIM startup messages:

``` bash
sudo grep -E 'syscheckd|real time monitoring|Directory set' /var/ossec/logs/ossec.log | tail -n 30
```

The lab confirmed messages indicating that `/opt/soc-test` was
configured for real-time monitoring and that the FIM daemon started.

## Generate file activity

``` bash
sudo touch /opt/soc-test/fim-proof.txt
echo "First FIM test $(date)" | sudo tee /opt/soc-test/fim-proof.txt
echo "Second FIM test $(date)" | sudo tee -a /opt/soc-test/fim-proof.txt
```

## Validate end-to-end alerting

1.  Confirm the agent is active.
2.  Confirm the FIM daemon is running.
3.  Confirm the real-time directory watch is reported in the agent log.
4.  Generate a new file modification after monitoring has started.
5.  In Wazuh Dashboard, widen the time range and search for FIM/syscheck
    events using the query language selected in Discover.
6.  Confirm the event refers to the expected path and agent.

Do not assume an event is missing solely because one guessed field or
data view returns no results. Inspect available event fields and the
actual Wazuh 5.x data view.

## Current lab result

FIM process startup and real-time monitoring of `/opt/soc-test` were
confirmed locally. The end-to-end FIM alert in the Wazuh Dashboard
remains pending validation.
