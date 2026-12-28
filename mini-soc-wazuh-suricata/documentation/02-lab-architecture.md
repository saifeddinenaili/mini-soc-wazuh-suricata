# 02 --- Lab architecture

## Topology

``` text
                  VMware virtual network
                       192.168.159.0/24

  Kali Linux                 Ubuntu Desktop
  192.168.159.149  ------->  192.168.159.147
  Test machine               Wazuh Agent + Suricata
                                    |
                                    | Wazuh agent connection
                                    | TCP 1517 (this Wazuh 5.x lab)
                                    v
                            Ubuntu Server
                            192.168.159.10
                            Wazuh Manager
                            Wazuh Indexer
                            Wazuh Dashboard
```

## Address plan

  VM               Example IP          Function
  ---------------- ------------------- ----------------------------
  Ubuntu Server    `192.168.159.10`    Central monitoring
  Ubuntu Desktop   `192.168.159.147`   Monitored endpoint and IDS
  Kali Linux       `192.168.159.149`   Controlled test source

These are the addresses used in the current lab. If VMware assigns
different addresses, update commands and examples accordingly.

## Network notes

-   The three virtual machines must be able to communicate on the
    selected VMware network.
-   The endpoint's network interface in the current setup is `ens33`.
-   The Wazuh Dashboard is accessed at `https://192.168.159.10`.
-   The agent communication port in this Wazuh 5.x deployment is TCP
    `1517`. Do not substitute legacy Wazuh 4.x enrollment/agent ports
    without checking the installed version and configuration.
-   Suricata monitors the endpoint's `ens33` interface.

## Connectivity checks

From Ubuntu Desktop, check the route to the manager:

``` bash
ip route get 192.168.159.10
```

Check the agent port:

``` bash
nc -vz 192.168.159.10 1517
```

From Kali, check reachability of the endpoint:

``` bash
ping -c 4 192.168.159.147
```

## Screenshot checklist

-   VMware virtual network settings.
-   Each VM's IP address (`ip -br addr`).
-   A topology diagram with addresses and roles.
