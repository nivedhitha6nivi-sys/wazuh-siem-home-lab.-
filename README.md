## Overview 

 To build a basic Wazuh setup for learning and experimentation.

## Objectives

Installing wazuh manager in vm ubuntu server and configuring wazuh archives using ossec.conf and restarting wazuh manager and filebeat. 

## Lab Environment 

- Hypervisor: VirtualBox
- VM: Ubuntu Server (Wazuh manager), Windows10 (Wazuh agent) 
- Network: Bridged Adapter, so the VM is on the same network as the host and can be reached from it. 

## Commands Used

Find the VM's IP address:

```bash
hostname -I
```
the exact ossec.conf change (the <logall> / <logall_json> setting) into true instead of false 

Restart the services after changing `ossec.conf`:

```bash
sudo systemctl restart wazuh-manager
```
then edit /etc/filebeat/filebeat.yml to enable archives 

```bash
sudo systemctl restart filebeat
```
The wazuh dashboard  


<img width="957" height="475" alt="Screenshot 2026-12-16 144335" src="https://github.com/user-attachments/assets/08fd9e1a-685b-4ec9-90a7-fcc60975f310" />

Index pattern created


<img width="959" height="475" alt="Screenshot 2026-12-16 144733" src="https://github.com/user-attachments/assets/5d91130c-93ef-42c0-b4ea-85824457054a" />

 The wazuh-archives* index pattern in Discover showed 1,281 events from the manager host (agent ID 000) over 24 hours. 


<img width="956" height="482" alt="Screenshot 2026-12-18 132558" src="https://github.com/user-attachments/assets/a6705eae-b15c-409f-8a28-34db9e25d1eb" />

## What I Learned
- How Wazuh collects, decodes, and stores events
- The difference between alerts and archives (archives keep all collected events)
- How to verify ingestion end to end: config, files, then dashboard

## Next Steps
- Connect a second machine as a Wazuh agent
- Trigger a failed SSH login and find it in the dashboard



