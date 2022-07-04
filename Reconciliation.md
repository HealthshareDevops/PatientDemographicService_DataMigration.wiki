Reconciliation

1. Get NHIs migrated to AWS database

`select ''''+NHI+''',' from Patients P 
join Identifiers I on p.Id= I.PatientId
where CreatedBy = 'Data Migration' or LastModifiedBy = 'Data Migration'`

2. Now find the missing messages by runnning the bewlo in Data migration DB

 `SELECT *
  FROM [MHIP_Data_Migration_TEST].[dbo].[Patient] where IsMigrated = 1
  and NHI not in()`

To get Lambda logs , run aws cli command
`>>aws logs filter-log-events --profile 151076133459_DeveloperDevAccess --log-group-name "/aws/lambda/PatientDemographic-MessageLambda" --start-time 1656631688482 --end-time 1656643509662> migr-logs.json`

`>>aws logs filter-log-events --profile 151076133459_DeveloperDevAccess --log-group-name "/aws/lambda/PatientDemographic-MessageLambda" --start-time 1656631688482 --end-time 1656643509662 --filter-pattern "Message Body" > migr-logs.json`