# Welcome to the Hipaas documentation wiki!

## Linux server environments:
* Development(Dev) Server
* QA Server
* Staging Server
* User Acceptance Testing (UAT) Server
* Production(Prod) Server

## Projects & Teams
| Project Name  | Maintainer |
| ------------- | ------------- |
| HPS  | Raja Mishra  |
| Arizona (AZ)  | Mansi Kariya & Ashwini Dhage|
| Newyork (NY) | |
| (KY) | |
| Magellan | |

## Python Team
| Name  | Email |  |
| ------------- | ------------- | ------------- |
| Brian Vicente | brian.vicente@hipaas.com |  |
| Krishna Bojja | krishna.bojja@hipaas.com |  |
| Aparna George | aparna.george@hipaas.com |  |
| Raja Mishra  | raja.mishra@hipaas.com | Developer|
| Mansi Kariya | mansi.kariya@hipaas.com | Developer |
| Ashwini Dhage | ashwini.dhage@hipass.com | Developer |


## Deployment (DevOps) Team
| Name  | Email |  |
| ------------- | ------------- | ------------- |
| Sriteja Raavi | sriteja.raavi@hipaas.com | Devops |
| Yogesh Chavan | yogesh.chavan@hipaas.com | Devops |


## Testing Team
| Name  | Email |  |
| ------------- | ------------- | ------------- |
| Shital Patil | shital.patil@hipaas.com | Tester |


## Frontend Team
| Name  | Email |  |
| ------------- | ------------- | ------------- |
| Vaibhav Ghatolkar | vaibhav.ghatolkar@hipaas.com | UI Developer | 

### Docker Commands

> * ` docker ps ` - List all running containers
> * ` docker images ` - Show container image
> * ` docker stop <container id>` - Stops the container for that particular id 
> * ` docker rmi -f <image name>` - To delete the container image
> * ` docker exec -it <container id> /bin/bash` - You can enter running docker container
> * ` docker logs <container id>` - To check container logs (NOTE : This command to be executed outside container)
> * ` docker-compose up -d` - To start the container (This command to be executed where correct docker file is located)

## 1. Project Name - HPS 
 
### HPS Development Server
* DC10HIPAASAUL02
* DC10HIPAASAUL03

### For COM_NAME, COM_ID, and other details refer to `docker-compose.yml` outside container

### DC10HIPAASAUL02
> * ` 	Purpose : Sprint 1 code file uploading`
> * ` 	Username : RaaviSri`
> * ` 	Password : 00000`
> * ` 	File upload location : /mnt/HPS/Enrollment_Files`

### DC10HIPAASAUL03
> * ` 	Purpose : Sprint 2 code`
> * ` 	Username : RaaviSri`
> * ` 	Password : 00000`
> * ` 	Code location : /home/RaaviSri/process_member_hps/ProcessEDI/Sprint_2/process_member_hps`

### Frontend
> * ` 	Maintainer : Vaibhav Ghatolkar`
> * ` 	Neo4j url : 10.229.36.13:7474`
> * ` 	Neo4j username : neo4j`
> * ` 	Neo4j password : hipaas2`
> * ` 	Frontend url : 10.229.36.13:30104 `
> * ` 	Frontend Username : hpsmolinaenrollment@hipaas.com`
> * ` 	Frontend Password : 00000`

### Database
> * ` 	Maintainer : Sriteja Raavi, Yogesh Chavan`
> * ` 	Database server : DC30HPSQDDW01`
> * ` 	Username : hipaas`
> * ` 	Password : 00000`
> * ` 	Database name : QNXT_ELIGPROC_CA_REB, QNXT_PLANDATA_CA_REB`

### HPS QA Server
* DC10HIPAASADL02
* DC10HIPAASADL03

### For COM_NAME, COM_ID, and other details refer to `docker-compose.yml` outside container

### DC10HIPAASADL02
> * ` 	Purpose : Sprint 1 code file uploading`
> * ` 	Username : RaaviSri`
> * ` 	Password : 00000`
> * ` 	File upload location : /home/HPS_ENROLLMENT_FILES`

### DC10HIPAASADL03
> * ` 	Purpose : Sprint 2 code`
> * ` 	Username : RaaviSri`
> * ` 	Password : 00000`
> * ` 	Code location : (Pending)`


### Frontend
> * ` 	Maintainer : Vaibhav Ghatolkar`
> * ` 	Neo4j url : http://10.229.4.247:7474/browser/`
> * ` 	Neo4j username : neo4j`
> * ` 	Neo4j password : hipaas2`
> * ` 	Frontend url : http://10.229.4.246:30104/`
> * ` 	Frontend username : hpsmolinaenrollment@hipaas.com`
> * ` 	Frontend password : 00000`

### Database
> * ` 	Maintainer : Sriteja Raavi, Yogesh Chavan`
> * ` 	Database server : DC30HPSQDDW02`
> * ` 	Username : hipaas`
> * ` 	Password : 00000`
> * ` 	Database name : QNXT_ELIGPROC_CA_REB, QNXT_PLANDATA_CA_REB`

### HPS UAT (User Acceptance Testing) Server (Backend)
* DC10HIPAASAUL04

### DC10HIPAASAUL04
> * ` 	Purpose : Sprint 1 & Sprint 2 code`
> * ` 	Username : RaaviSri`
> * ` 	Password : 00000`
> * ` 	File upload location : /home/RaaviSri/ProcessEDI/ProcessEDI/`

### Frontend
> * ` 	Maintainer : Vaibhav Ghatolkar`
> * ` 	Neo4j url : 10.229.36.52:7687`
> * ` 	Neo4j username : neo4j`
> * ` 	Neo4j password : hipaas2`
> * ` 	Frontend url : `
> * ` 	Frontend username : `
> * ` 	Frontend password : 00000`

### Database
> * ` 	Maintainer : Sriteja Raavi, Yogesh Chavan`
> * ` 	Database server : DC10HPSQDUW02`
> * ` 	Username : hipaas`
> * ` 	Password : 00000`
> * ` 	Database name : QNXT_PLANDATA_CA_REB_INB`


## 2. Project Name - Arizona (AZ)
 
### Arizona Development Server
* DC10HIPAASAQL03

### DC10HIPAASAQL03
> * ` 	Purpose : Sprint 1 & Sprint 2 both on same server`
> * ` 	Username : RaaviSri`
> * ` 	Password : 00000`
> * ` 	File upload location : /mnt/AZ/enrollmentfiles/`
> * ` 	Code location (Sprint 1) outside container : /home/RaaviSri/az_edi_staging/AZ_EDI_Staging`
> * ` 	Code location (Sprint 2) outside container : /home/RaaviSri/az_process_edi/AZ_ProcessEDI`

### Frontend
> * ` 	Maintainer : Vaibhav Ghatolkar`
> * ` 	Neo4j url : http://10.229.36.52:7474`
> * ` 	Neo4j username : neo4j`
> * ` 	Neo4j password : hipaas2`
> * ` 	Frontend Url :  `
> * ` 	Frontend username : hpsmolinaenrollment@hipaas.com`
> * ` 	Frontend password : 00000`

### SQL Database
> * ` 	Maintainer : Sriteja Raavi, Yogesh Chavan`
> * ` 	SQL database server : DC30Q56UN1DDW01`
> * ` 	SQL database username : hipaas`
> * ` 	SQL database password : `
> * ` 	Database name : QNXT_PLANDATA_NM`


### Arizona QA Server
* DC10HIPAASDQL05

### DC10HIPAASDQL05
> * ` 	Purpose : Sprint 1 & Sprint 2 both on same server`
> * ` 	Username : RaaviSri`
> * ` 	Password : 00000`
> * ` 	File upload location : /mnt/AZ/enrollmentfiles/`
> * ` 	Code location (Sprint 1) outside container : /home/RaaviSri/AZ_Staging/EDI_Staging_AZ`
> * ` 	Code location (Sprint 2) outside container : /home/RaaviSri/AZ_ProcessEDI/ProcessEDI_AZ`

### Frontend
> * ` 	Maintainer : Vaibhav Ghatolkar`
> * ` 	Neo4j url : `
> * ` 	Neo4j username : neo4j`
> * ` 	Neo4j password : hipaas2`
> * ` 	Frontend Url :  `
> * ` 	Frontend username : hpsmolinaenrollment@hipaas.com`
> * ` 	Frontend password : 00000`

### SQL Database
> * ` 	Maintainer : Sriteja Raavi, Yogesh Chavan`
> * ` 	SQL database server : `
> * ` 	SQL database username : hipaas`
> * ` 	SQL database password : `
> * ` 	Database name : `

## 3. Project Name - Megellan

### Megellan Staging Server
* DC10HIPAASAQL03

### DC10HIPAASAQL03
> * ` 	Purpose : File uploading`
> * ` 	Username : RaaviSri`
> * ` 	Password : 00000`
> * ` 	File upload location : /mnt/MCC/Enrollment_Files/`
> * ` 	Code location outside container : /home/RaaviSri/EDI_Staging/`

### Frontend
> * ` 	Maintainer : Vaibhav Ghatolkar`
> * ` 	Neo4j url : `
> * ` 	Neo4j username : neo4j`
> * ` 	Neo4j password : hipaas2`
> * ` 	Frontend Url : http://10.229.4.246:30104/`
> * ` 	Frontend username : hpsmolinaenrollment@hipaas.com`
> * ` 	Frontend password : 00000`

### SQL Database
> * ` 	Maintainer : Sriteja Raavi, Yogesh Chavan`
> * ` 	SQL database server : DC30Q56UN1DQW01, DC30Q56UN1DQW02`
> * ` 	SQL database username : hipaas`
> * ` 	SQL database password : `
> * ` 	Database name : QNXT_PLANDATA_UNV_SIT, QNXT_ELIGPROC_UNV, MMW_STG`

### Megellan QA Server

* (Servername)

### (Servername)
> * ` 	Purpose : `
> * ` 	Username : RaaviSri`
> * ` 	Password : 00000`
> * ` 	File upload location : `
> * ` 	Code location (Sprint 1) outside container : `
> * ` 	Code location (Sprint 2) outside container : `

### Frontend
> * ` 	Maintainer : Vaibhav Ghatolkar`
> * ` 	Neo4j url : `
> * ` 	Neo4j username : neo4j`
> * ` 	Neo4j password : hipaas2`
> * ` 	Frontend Url :  `
> * ` 	Frontend username : `
> * ` 	Frontend password : `

### SQL Database
> * ` 	Maintainer : Sriteja Raavi, Yogesh Chavan`
> * ` 	SQL database server : `
> * ` 	SQL database username : hipaas`
> * ` 	SQL database password : `
> * ` 	Database name : `


# Molina Machines 
> * ` 	Machine 1 : DC01BZEDAPDWV23`
> * ` 	Machine 2 : DC01BZEDAPDWV22`

## Contact

| Name  | Email |  |
| ------------- | ------------- | ------------- |
| Kaustubh Deokule | kaustubh.deokule@hipaas.com | | 

