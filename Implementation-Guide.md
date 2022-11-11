# MHIP-206 - Data migration to Dev/Test/Prod RDS

### Databases
>  **Source Database**: Message Audit Database 
> > Dev - SQL-D-001, MCP_MessageAudit_D

> > Test - TCM01-GPLS-T-01, CP_T_MessageAudit

> > Prod - PCM02-LS-P_02, INT_P_MessageAudit


> **Migration Database**: RDM-D-001 , MHIP_Data_Migration
- Create new DBs as necessary using the [dacpac](https://healthsharenz.sharepoint.com/sites/PJ045RegionalHealthInteroperabilityPlatform/Shared%20Documents/Forms/AllItems.aspx?ga=1&id=%2Fsites%2FPJ045RegionalHealthInteroperabilityPlatform%2FShared%20Documents%2FGeneral%2FDelivery%2F03%5FBuild%2FDevelopment%2FData%20Migration&viewid=53bd07bc%2D15eb%2D4db9%2Da2de%2D460029da8780)

> **Destination DB**: AWS RDS databases

> > Dev - patientdemographic-d-database.cxmrw3ivvhop.ap-southeast-2.rds.amazonaws.com, PatientDemographicService.App

> > Test , patientdemographic-t-database.crlacdg5gp2a.ap-southeast-2.rds.amazonaws.com, PatientDemographicService.App

>> Prod , patientdemographic-p-database.cxbceiohr3nh.ap-southeast-2.rds.amazonaws.com, PatientDemographicService.App

## Pre-requisites: ## 

![image](https://user-images.githubusercontent.com/99846475/176788802-d4d02083-dfea-4c7d-8636-52f427ca21a2.png)

## Preparation
### RDM-D-001 , MHIP_Data_Migration
Make sure the following tables and stored procedure exists in the newly created Migration Database.

![image](https://user-images.githubusercontent.com/99846475/196339306-33336e41-51dd-4020-bf99-a1223f77b1b3.png)


Update configuration table with MessageIds to start with ( Get the messageIds from MAD DB)

![image](https://user-images.githubusercontent.com/99846475/196339263-8f47cf4d-2fd1-4c5a-b561-c1a21e7af379.png)

### Rhapsody Routes: RDM-D-001 

Open up Rhapsody IDE on the server

Route Folders 

![image](https://user-images.githubusercontent.com/99846475/172753993-a0933ee1-82b8-43e8-98b4-616a8766e39c.png)

### Extraction from MAD
1. Set DHB Property - the value in the DHB property determines which messages to read from MAD. Change it to other DHBs if you want to process other DHB messages.
  
![image](https://user-images.githubusercontent.com/99846475/172754578-8adcbc15-08ff-47fc-9c4b-1d96969bf379.png)

2. Update MAD database details if necessary

![image](https://user-images.githubusercontent.com/99846475/174912767-74ad11be-b1a6-4dd3-a14d-bd86a822e8fe.png)

![image](https://user-images.githubusercontent.com/99846475/174912319-09685606-6349-408e-bbf0-89240d4d505a.png)

3. Update staging database(MHIP_Data_Migration) details if necessary. Recommend using a new DB for each environment. 
6 Places

![image](https://user-images.githubusercontent.com/99846475/174912687-44bb6f94-f309-483b-bbc5-12b3ae027282.png)

![image](https://user-images.githubusercontent.com/99846475/174912881-5e132ec5-9ca2-4217-a0b7-672ae2fda5b1.png)

![image](https://user-images.githubusercontent.com/99846475/174912956-65857ed4-bd1e-4e0a-abb8-a35bc09cfd38.png)
![image](https://user-images.githubusercontent.com/99846475/176100206-dd558a14-aa20-4706-8732-2a50c02391b5.png)


4. Update the pointer of the last read message - Migration DB keeps a record of the last read message Id. The route will only process any message that is received after the last processed message Id. This value can be updated by running an update command on the migration database table. 

![image](https://user-images.githubusercontent.com/99846475/172755166-0c1402d3-1d64-4d44-91bb-7f9d3ee2dc7d.png)

5. Start the routes and comm points,  - The below routes and comm points needs to be started. The timer has to be started at last.
 
![image](https://user-images.githubusercontent.com/99846475/172756147-48759580-e85a-4b5d-a220-405cd9510cc3.png)

![image](https://user-images.githubusercontent.com/99846475/176100599-5cf5961e-11ae-45de-9eaa-00b6fe20ba87.png)

6. The route will process the message , extract the information and store it in [MHIP_Data_Migration].[dbo].[Patient] table.

7. Each message will have a corresponding entry in the patient table. If the same patient information is received in a later HL7 message, the previous rows will be marked as 'processed' and will be excluded from the migration. This will be marked as not the latest version. 
 
![image](https://user-images.githubusercontent.com/99846475/172755602-bdcb96ff-edc2-4e1b-97ad-243ffc0f4e40.png)

8. Repeat the process for each DHB. 
9. Once the extraction is complete, stop the timer. 
10. Once all DHBs are complete, run this stored proc in the MHIP_Data_MIgrastion DB. This will flag any duplicate NHIs from the patient table.

`EXEC usp_Patient_UpdateDuplicatesFinal` 


### Change destination

1. Update AWS Patient service Rest client to point to appropriate destination server.
![image](https://user-images.githubusercontent.com/99846475/176793848-65012e64-aa7a-4580-983c-336989ef58d4.png)



### Migration to AWS
1. Set batch for the records that needs to be migrated.

`UPDATE Patient set batch = 100 where IsProcessed = 0 and IsLatestVersion = 1`   

OPTIONAL: This can be used to re-migrate already migrated records:       
`update Patient set Batch = 100, IsProcessed = 0, IsMigrated = 0, ProcessedDate = null, MigrationMessage = null
where Id in ( select top 10 id from Patient where IsLatestVersion = 1 order by DateCreated desc)`

`update Patient set Batch = 102, IsProcessed = 0, IsMigrated = 0, ProcessedDate = null, MigrationMessage = null 
where NHI in () and islatestversion = 1`

2. Set batch in the stored procedure - MHIP_Data_Migration, [usp_Patient_GetByBatch]
![image](https://user-images.githubusercontent.com/99846475/172756835-9ad0f92c-ff9d-4d3e-b17c-a2986d4899d1.png)

3. Start the routes and comm points,  - The below routes and comm points needs to be started. The timer has to be started at last.

![image](https://user-images.githubusercontent.com/99846475/172756928-6e9ce1f1-384f-4478-b588-7d68c60eadae.png)
![image](https://user-images.githubusercontent.com/99846475/176788512-c973b81f-5ff7-4937-bbf0-80d9a226b9e4.png)


**# UPDATE**

The MAD database read has been later modified to use PowerShell script instead of direct database component in Rhapsody

![image](https://user-images.githubusercontent.com/99846475/201263852-3a612184-d2ce-4f31-ad26-aa82a6463258.png)


The powershell script is in RDM-D-001\D:\MHIP\MHIP Patient Migration\MHIPMessageReplay.ps1

![image](https://user-images.githubusercontent.com/99846475/201263897-1684554c-d373-49c6-8394-2711e8d7404b.png)

Update the below params to change the source.
 
![image](https://user-images.githubusercontent.com/99846475/201263615-de08ec36-173d-4a22-978a-f2a237c135ea.png)

