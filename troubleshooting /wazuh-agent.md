 Troubleshot an agent stuck on "Never connected" by testing ports, re-enrolling the agent and correcting a wrong manager IP in ossec.conf.
 
<img width="659" height="488" alt="Screenshot 2026-12-23 133641" src="https://github.com/user-attachments/assets/538d8738-1a3c-49b0-9582-8471b85c51ce" />
 
to re-enroll the agent: 

```bash 
& "C:\Program Files (x86)\ossec-agent\agent-auth.exe" -m <WAZUH_MANAGER_IP> -A WinDows10 

````
<img width="612" height="389" alt="Screenshot 2026-12-23 135653" src="https://github.com/user-attachments/assets/d55da084-0759-40a3-9e49-3556b7cad97f" /> 

1. Open the config file
```bash 
notepad "C:\Program Files (x86)\ossec-agent\ossec.conf" 
````
2. Change line 11 to the correct ip address 
```bash 
<address>WAZUH_MANAGER_IP</address> 
````
3. Restart the agent
```bash 
Restart-Service -Name WazuhSvc 
``` 
4. Confirm the change
```bash 
Select-String -Path "C:\Program Files (x86)\ossec-agent\ossec.conf" -Pattern "<address>" 
``` 

<img width="655" height="374" alt="Screenshot 2026-12-23 140932" src="https://github.com/user-attachments/assets/bb83af08-6ff3-4c35-99b4-ed86805394d0" />

<img width="682" height="483" alt="Screenshot 2026-12-23 141338" src="https://github.com/user-attachments/assets/622e305e-1324-48f9-877e-1a6c2212b9d1" />

