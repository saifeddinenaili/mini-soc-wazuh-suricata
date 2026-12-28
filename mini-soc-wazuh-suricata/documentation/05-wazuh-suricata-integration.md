# 05 --- Wazuh and Suricata integration

## Objective

Forward Suricata EVE JSON records from the Ubuntu Desktop endpoint to
the Wazuh platform through the installed Wazuh Agent.

## Confirm the EVE file

On Ubuntu Desktop:

``` bash
sudo test -r /var/log/suricata/eve.json && echo "EVE file is readable"
sudo ls -l /var/log/suricata/eve.json
```

The current lab's EVE file is owned by the Suricata service account and
has world-readable permissions. Do not loosen permissions unnecessarily;
use a least-privilege approach if permissions differ.

## Agent configuration

The lab agent configuration contains a `localfile` entry under an
`ossec_config` section:

``` xml
<ossec_config>
  <localfile>
    <log_format>json</log_format>
    <location>/var/log/suricata/eve.json</location>
  </localfile>
</ossec_config>
```

Important: - Preserve existing configuration blocks. - Do not add
duplicate entries if an equivalent entry already exists. - Check XML
structure and the installed Wazuh version before editing. - Back up the
configuration before making changes.

Example backup:

``` bash
sudo cp /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.backup
```

After a deliberate configuration change, restart and verify the agent:

``` bash
sudo systemctl restart wazuh-agent
sudo systemctl is-active wazuh-agent
```

## Verify locally

Generate a test event as described in `06-detection-tests.md`, then
inspect Suricata alerts:

``` bash
sudo grep '"event_type":"alert"' /var/log/suricata/eve.json | tail -n 10
```

## Verify in Wazuh Dashboard

Open the dashboard's Discover/events view and select the relevant Wazuh
data view for your installation. Search for Suricata integration events.
In this lab, the field `wazuh.integration.name` was observed with value
`suricata`.

Example search (use the query language selected in the dashboard):

``` text
wazuh.integration.name: suricata
```

If no event appears: 1. Confirm a new Suricata alert exists in
`eve.json`. 2. Confirm the agent is active. 3. Confirm the `localfile`
path and JSON log format. 4. Check agent logs for logcollector errors.
5. Widen the dashboard time range. 6. Clear filters and verify the
selected data view.

## Evidence

-   Relevant agent configuration with secrets omitted.
-   Agent active after restart.
-   Suricata EVE alert in the local file.
-   Matching event in Wazuh Dashboard.
