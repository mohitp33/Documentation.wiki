Welcome to the Hipaas Documentation wiki!

**1.** **HPS-DEV**

	> ***** HPS-DEV LINUX SERVER'S *****

> 	- SERVER : DC10HIPAASAUL02 
> 	- PURPOSE : File uploading
> 	- USERNAME : RaaviSri
> 	- PASSWORD : Sri@9491#
> 	- FILE UPLOAD PATH : /mnt/HPS/Enrollment_Files

	- SERVER : DC10HIPAASAUL03 
	- PURPOSE : Code
	- USERNAME : RaaviSri
	- PASSWORD : Sri@9491#
	- CODE PATH : /home/RaaviSri/process_member_hps/ProcessEDI/Sprint_2/process_member_hps

	***** HPS-DEV FRONTEND *****

	- HIPASS URL : 10.229.36.13:30104
	- NEO4J URL :  10.229.36.13:7474
	- USERNAME : hpsmolinaenrollment@hipaas.com
	- PASSWORD : Secure123#

	***** HPS-DEV DATABASE *****

	- SERVER : DC30HPSQDDW01
	- PASSWORD : 98ywrfWERT4t
	- DATABASE : QNXT_ELIGPROC_CA_REB, QNXT_PLANDATA_CA_REB

2. HPS-QA
	***** HPS-QA LINUX SERVER'S *****

	- SERVER : DC10HIPAASADL02 
	- PURPOSE : File uploading
	- USERNAME : RaaviSri
	- PASSWORD : Sri@9491#
	- FILE UPLOAD PATH : /home/HPS_ENROLLMENT_FILES

	- SERVER : DC10HIPAASADL03 
	- PURPOSE : Code
	- USERNAME : RaaviSri
	- PASSWORD : Sri@9491#
	- CODE PATH : In container

	***** HPS-QA FRONTEND *****

	- HIPAAS URL : http://10.229.4.246:30104/
	- NEO4J URL :  http://10.229.4.247:7474/browser/
	- USERNAME : hpsmolinaenrollment@hipaas.com
	- PASSWORD : Secure123#

	***** HPS-QA DATABASE *****

	- SERVER : DC30HPSQDDW02
	- PASSWORD : 98ywrfWERT4t
	- DATABASE : QNXT_ELIGPROC_CA_REB, QNXT_PLANDATA_CA_REB

3. Molina Machines:

	- DC01BZEDAPDWV23
	- DC01BZEDAPDWV22

4. HPS-QA deployment on Jenkins.

	- Username : admin
	- Password : Sri$9491
	- URL : http://10.229.4.247:8080/job/hpsprocessmemberqa/job/hps-dev/
	- Pipeline name : hps-dev


5. Magellan Stagging
	***** LINUX SERVER'S *****

	- SERVER : DC10HIPAASAQL03
	- PURPOSE : File uploading
	- USERNAME : RaaviSri
	- PASSWORD : Sri@9491#
	- FILE UPLOAD PATH : /mnt/MCC/Enrollment_Files/

	- SERVER : DC10HIPAASAQL03 
	- PURPOSE : Code
	- USERNAME : RaaviSri
	- PASSWORD : Sri@9491#
	- CODE PATH : /home/RaaviSri/EDI_Staging/

	***** HPS-QA FRONTEND *****

	- HIPAAS URL : http://10.229.4.246:30104/
	- NEO4J URL :  http://10.229.4.247:7474/browser/
	- USERNAME : hpsmolinaenrollment@hipaas.com
	- PASSWORD : Secure123#

	***** HPS-QA DATABASE *****

	- SERVER : DC30HPSQDDW02
	- PASSWORD : 98ywrfWERT4t
	- DATABASE : QNXT_ELIGPROC_CA_REB, QNXT_PLANDATA_CA_REB




********** NY **************

DC10HIPAASAQL03 is staging
DC10HIPAASADL03 is QNXT

