# 03 --- Wazuh installation and agent enrollment

## Deployment

The central Wazuh platform is installed on Ubuntu Server. The deployment
used the Wazuh 5.x installation procedure and includes the Manager,
Indexer and Dashboard.

> Record the exact package versions and installation method used in your
> environment. Do not publish generated passwords or private
> certificates.

## Access the dashboard

Open:

``` text
https://192.168.159.10
```

Use the administrator credentials generated during installation. Keep
the credentials private and store them in a password manager.

## Confirm server services

On Ubuntu Server:

``` bash
hostname -I
sudo systemctl is-active wazuh-manager
```

If the service name differs in your installation, inspect installed
Wazuh services rather than assuming a service name.

## Enroll the Ubuntu Desktop agent

Use the Wazuh 5.x agent enrollment procedure corresponding to the
installed release. Configure the manager address as:

``` text
192.168.159.10
```

The current lab uses TCP port `1517` for agent communication. Confirm
the configured port on both manager and agent before troubleshooting
firewall rules.

On Ubuntu Desktop:

``` bash
sudo systemctl is-active wazuh-agent
```

Check connectivity to the manager:

``` bash
nc -vz 192.168.159.10 1517
```

## Verify in the dashboard

Open the Wazuh Dashboard and confirm that the endpoint appears as an
enrolled/active agent. In this lab, the endpoint was displayed with
agent ID `001` and name `saif`.

## Troubleshooting checklist

-   Confirm both VMs use the expected VMware network.
-   Confirm the manager IP is correct in the agent configuration.
-   Confirm TCP `1517` is reachable.
-   Check the agent service state and agent logs.
-   Check the manager service and logs.
-   Do not regenerate certificates or replace certificate files as a
    first troubleshooting step.

## Evidence to capture

-   Dashboard showing the enrolled endpoint.
-   Agent service active on Ubuntu Desktop.
-   Successful TCP connectivity check to the manager.
-   Redact credentials and tokens from all screenshots.
