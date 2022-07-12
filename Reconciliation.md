Reconciliation

1. Get NHIs migrated to AWS database

`select ''''+NHI+''',', * from Patients P join Identifiers I on p.Id= I.PatientId
where (CreatedBy = 'Data Migration' and CreatedDate> '2022-07-12')
or (LastModifiedBy = 'Data Migration' and LastModifiedDate > '2022-07-12')
order by NHI`

2. Now find the missing messages by runnning the below in Data migration DB

 `SELECT *
  FROM [MHIP_Data_Migration_TEST].[dbo].[Patient] where IsMigrated = 1
  and NHI not in()`

3. Get Lambda logs
To get Lambda logs , run aws cli command
`>>aws logs filter-log-events --profile 151076133459_DeveloperDevAccess --log-group-name "/aws/lambda/PatientDemographic-MessageLambda" --start-time 1656631688482 --end-time 1656643509662> migr-logs.json`

`>>aws logs filter-log-events --profile 151076133459_DeveloperDevAccess --log-group-name "/aws/lambda/PatientDemographic-MessageLambda" --start-time 1656631688482 --end-time 1656643509662 --filter-pattern "Message Body" > migr-logs.json`

4. Search for any invalid NHIs in Lambda logs(MT - This may change due to NHI validation changes)

    Error Key -> "create failure. (Nhi format should be valid"

5. Search for any out of sequence messages in Lambda logs

    Error Key - > "Messge event date is earlier than existing one."

    Search for the key word - > "Updating" - this would give all NHIs that's marked for updating.

6. Search remaining NHIs in the Lambda logs

   To search multiple values in notepad++

   ![image](https://user-images.githubusercontent.com/99846475/177143482-323ec03a-1dae-4b5f-b172-79ec259673f1.png)
