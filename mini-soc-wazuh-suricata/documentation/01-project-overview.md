# 01 --- Project overview

## Context

This project implements a small Security Operations Center (SOC) lab
using virtual machines. Wazuh centralizes endpoint-security data, while
Suricata inspects network traffic and generates IDS events.

## Objectives

1.  Deploy Wazuh Manager, Indexer and Dashboard on Ubuntu Server.
2.  Register an Ubuntu Desktop endpoint with the Wazuh Manager.
3.  Install Suricata on the endpoint and monitor its network interface.
4.  Forward Suricata EVE JSON events to Wazuh.
5.  Create local Suricata signatures and generate controlled test
    traffic.
6.  Configure File Integrity Monitoring (FIM) on a dedicated test
    directory.
7.  Document detection evidence and investigation workflow.

## Components

-   **Wazuh:** centralized collection, analysis and visualization of
    security events.
-   **Wazuh Agent:** endpoint-side collection and monitoring.
-   **Suricata:** network IDS that inspects packets and writes events to
    EVE JSON.
-   **Kali Linux:** generates controlled test traffic in the isolated
    lab.
-   **VMware Workstation:** provides the virtual network and machines.

## Scope and limitations

The lab demonstrates basic event collection and detection. It is not a
production SOC and does not provide high availability, enterprise-scale
retention, or a complete incident-response process. Detection coverage
depends on rules, traffic visibility, endpoint configuration and
successful event ingestion.

## Results status

ICMP detection and its visibility in Wazuh have been confirmed. Local
SSH failure logs and FIM real-time monitoring have been confirmed on the
endpoint, but their corresponding Wazuh dashboard alerts remain to be
validated. Nmap detection has not been confirmed.
