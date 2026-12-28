# 04 --- Suricata installation and configuration

## Install

On Ubuntu Desktop:

``` bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository -y ppa:oisf/suricata-stable
sudo apt update
sudo apt install -y suricata jq
```

Check the version:

``` bash
suricata --build-info | head
```

The lab endpoint used Suricata `8.0.9`.

## Identify the interface

``` bash
ip -br addr
ip route
```

The monitored interface in this lab is `ens33`. Use the actual interface
name from your VM.

## Configure HOME_NET

Edit the Suricata configuration:

``` bash
sudo nano /etc/suricata/suricata.yaml
```

Set the protected lab network appropriately:

``` yaml
vars:
  address-groups:
    HOME_NET: "[192.168.159.0/24]"
    EXTERNAL_NET: "!$HOME_NET"
```

Ensure the capture configuration uses the correct interface. This lab
uses AF_PACKET on `ens33`. Preserve the rest of the installed
configuration and avoid replacing the entire YAML file with a short
example.

## Update rules

``` bash
sudo suricata-update
```

## Validate configuration

``` bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

Resolve any reported configuration errors before restarting the service.

## Start and verify

``` bash
sudo systemctl enable --now suricata
sudo systemctl status suricata --no-pager
```

Inspect recent EVE events:

``` bash
sudo tail -n 10 /var/log/suricata/eve.json
```

## EVE JSON

Suricata writes structured events to:

``` text
/var/log/suricata/eve.json
```

The Wazuh agent reads this file in the integration step. Ensure the file
exists and that the agent process can read it.

## Evidence

-   Suricata version.
-   Successful `suricata -T` validation.
-   Suricata service active.
-   EVE JSON file present.
-   Correct interface and HOME_NET settings (hide unrelated sensitive
    details).
