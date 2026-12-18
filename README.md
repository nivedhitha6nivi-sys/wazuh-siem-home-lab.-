
# Overview 

to build basic wazuh  how to build a basic Wazuh setup for learning and experimentation.

# Objectives

Installing wazuh manager in vm ubuntu server and configuring wazuh archives using ossec.conf and restarting wazuh manager and filebeat. 

# Lab Environment 

VM Ubuntu server for wazuh manager 

Network Configuration: 
Use Bridged Adapter in VirtualBox to place the Ubuntu server on the same network as the host. This allows access between host and guest.

## Commands Used

Find the VM's IP address:

```bash
hostname -I
ipconfig 
```
the exact ossec.conf change (the <logall> / <logall_json> setting) into true instead of false 

Restart the services after changing `ossec.conf`:

```bash
sudo systemctl restart wazuh-manager
sudo systemctl restart filebeat
```

<img width="957" height="475" alt="Screenshot 2026-12-16 144335" src="https://github.com/user-attachments/assets/08fd9e1a-685b-4ec9-90a7-fcc60975f310" />


<img width="959" height="475" alt="Screenshot 2026-12-16 144733" src="https://github.com/user-attachments/assets/5d91130c-93ef-42c0-b4ea-85824457054a" />



