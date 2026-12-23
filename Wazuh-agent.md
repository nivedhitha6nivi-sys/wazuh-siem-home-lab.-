# Objectives  

- Connect a second machine as a Wazuh agent in Windows10 Virtual machine 
- Learn to troubleshoot wazuh agent from "never connected" to "Active" state 
- Trigger a failed SSH login and find it in the dashboard
  
## Lab Architecture
## Lab Architecture

```mermaid
flowchart LR
    A["<b>Windows 10 VM</b><br/>Wazuh Agent"] --> B["<b>Ubuntu Server VM</b><br/>Wazuh Manager, Indexer & Dashboard"]

    style A fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#000
    style B fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#000
```






