# 06 --- Controlled detection tests

Run these tests only in your isolated lab or on systems for which you
have explicit authorization. Record the date, source, destination,
command, expected result and observed result.

## Test 1 --- ICMP echo request (verified)

From Kali Linux:

``` bash
ping -c 4 192.168.159.147
```

On Ubuntu Desktop:

``` bash
sudo grep '"event_type":"alert"' /var/log/suricata/eve.json | grep 'LAB ICMP Ping Detected' | tail -n 5
```

Expected custom signature: `LAB ICMP Ping Detected`, SID `1000001`.

Observed in this lab: - Source: `192.168.159.149` - Destination:
`192.168.159.147` - ICMP Echo Request (type 8) - Suricata alert was
visible locally and later appeared in Wazuh Dashboard.

An IDS alert with `action: allowed` means traffic was detected, not
blocked.

## Test 2 --- Nmap reconnaissance (not confirmed)

A basic lab scan was previously attempted:

``` bash
nmap -sS -sV -p 22,80,443 192.168.159.147
```

Check Suricata alerts:

``` bash
sudo grep '"event_type":"alert"' /var/log/suricata/eve.json | tail -n 20
```

Do not report this test as successful unless a relevant alert is
actually observed and correlated with the test.

## Test 3 --- SSH authentication failures (partially verified)

Ensure SSH is enabled on Ubuntu Desktop:

``` bash
sudo systemctl enable --now ssh
sudo systemctl status ssh --no-pager
sudo ss -lntp | grep ':22'
```

From Kali, attempt to connect to the endpoint and deliberately use an
incorrect password for a test account you control. Do not perform
repeated high-volume attempts.

On Ubuntu Desktop, inspect authentication logs:

``` bash
sudo grep -E 'Failed password|Invalid user' /var/log/auth.log | tail -n 20
```

In this lab, failed-password entries from Kali were observed locally for
the existing user `saif`. This confirms local authentication logging
only; Wazuh dashboard visibility remains to be verified.

## Test 4 --- FIM file change (agent-side monitoring verified)

On Ubuntu Desktop, create a test directory and file:

``` bash
sudo mkdir -p /opt/soc-test
sudo touch /opt/soc-test/fim-proof.txt
echo "FIM verification $(date)" | sudo tee /opt/soc-test/fim-proof.txt
```

The Wazuh agent log confirmed that `/opt/soc-test` was configured for
real-time monitoring and that the FIM daemon started. A corresponding
FIM alert in the Wazuh Dashboard has not yet been confirmed in this lab.

## Results table

  Test           Local evidence                Wazuh dashboard evidence   Status
  -------------- ----------------------------- -------------------------- ----------
  ICMP           Suricata alert                Confirmed                  Verified
  Nmap           Not confirmed                 Not confirmed              Pending
  SSH failures   `/var/log/auth.log` entries   Not confirmed              Partial
  FIM            Real-time watch started       Not confirmed              Partial

## Evidence naming

Use descriptive names, for example: - `01-kali-icmp-ping.png` -
`02-suricata-icmp-alert.png` - `03-wazuh-icmp-event.png` -
`04-ssh-auth-log.png` - `05-fim-realtime-started.png` -
`06-fim-dashboard-event.png` (only after verified)
