This page is for new joiners in the python team. 

***

### Python Team

| Name  | Email | Designation | Location |
| ------------- | ------------- | ------------- | ------------- |
| Brian Vicente | brian.vicente@hipaas.com | Manager | Offshore |
| Krishna Bojja | krishna.bojja@hipaas.com |  | Offshore |
| Aparna George | aparna.george@hipaas.com |  | Offshore |
| Raja Mishra  | raja.mishra@hipaas.com | Developer| India |
| Mansi Kariya | mansi.kariya@hipaas.com | Developer | India |
| Ashwini Dhage | ashwini.dhage@hipass.com | Developer | India |

***

### HR Team
| Name  | Email | Department | Location |
| ------------- | ------------- | ------------- | ------------- |
| Rohith Nampally | rohith.nampally@hipaas.com | HR | India |

***

### Devops 
| Name  | Email | Department | Location |
| ------------- | ------------- | ------------- | ------------- |
| Sriteja Raavi | sriteja.raavi@hipaas.com | Devops | Offshore |
| Yogesh Chavan | yogesh.chavan@hipaas.com | Devops | Offshore |

***

### Weekly timesheet & Molina Machine related queries
| Name  | Email | Department | Location |
| ------------- | ------------- | ------------- | ------------- |
| Nitin Datar | nitin.datar@hipaas.com |  | India |

***

# Local machine setup & installation

### Go through the details below & the installation process which needs to be done on your machine.

### 1. For Windows Machine 
* `Slack`
* `Teams`
* `Zoom`
* `Linux(Ubuntu20 or latest) (If going Linux as the guest machine on virtual-box)`
* `Python3.8`
* `Code Editor (PyCharm, VS Code, or any other which is comfortable for you)`
* `Neo4j, MySQL, SQL`
* `Notepad ++`
* `GitHub (Get access from Kaustubh Deokule kaustubh@hipaas.com)`
* `Jira (Get access from Kaustubh Deokule kaustubh@hipaas.com or Aparna George aparna.george@hipaas.com)`

***

### 2. For Linux Machine 
* `Linux(Ubuntu20 or latest) if using direct as host machine`
* `Slack`
* `Teams`
* `Zoom`
* `Code Editor (PyCharm, VS Code, or any other which is comfortable for you)`
* `Neo4j, MySQL, SQL`
* `GitHub (Get access from Kaustubh Deokule kaustubh@hipaas.com)`
* `Jira (Get access from Kaustubh Deokule kaustubh@hipaas.com or Aparna George aparna.george@hipaas.com)`

***

# Local Machine VPN Setup to connect with AWS servers.

> * ` 	Server Hostname : 10.0.1.65 for process 837 & 835 (merged) frontend on 10.0.1.65.`
> * `   Server Hostname: 10.0.1.66 for process 834.`

### 1. Download below Pem Key attached in your email to your preferred location.
1. BsupergoodV.pem
2. HIPAAS_OFFSHORE.pem
        
### 2. Generate VPN Username & password from Yogesh Chavan (yogesh.chavan@hipaas.com)

* Step1: Access the below link with your username & password.
  - https://54.189.225.135:943/?src=connect
        
* Step2: Enter Username & Password.
        
* Step3: Download VPN for Linux/Windows depending on OS you are using.
  - If using windows download MobaXterm (Portable Edition).
  - For Linux can be accessible from the terminal.
        
* Step4: Execute the below command to access the server (65 * 66)
  - ssh -i BsupergoodV.pem centos@10.0.1.66
        
### 3. Below commands only if needed:
 - openvpn --config client.ovpn --auth-user-#pass
 - To start a session - openvpn3 session-start --config client.ovpn

### 4. Enrollment Teams Discussion Call (9.30 am India time) daily 
**Link :** https://teams.microsoft.com/l/meetup-join/19%3ameeting_MGJlMmUxZmMtMDIzNS00ZWI1LThlMjEtNThmNTViYTAzYWFh%40thread.v2/0?context=%7b%22Tid%22%3a%226c8f98e3-7080-4ca8-a87f-448a1068c3e6%22%2c%22Oid%22%3a%22d7960d3d-7004-46ab-aeab-8c8f10932660%22%7d

***

# Molina Laptop

**Contact Person**

1. Mansi Kariya mansi.kariya@hipaas.com
2. Brian Vicente brian.vicente@hipaas.com
3. Rohith Nampally rohith.nampally@hipaas.com 
