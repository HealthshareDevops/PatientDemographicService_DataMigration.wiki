Reconciliation

1. Get NHIs migrated to AWS database

`select ''''+NHI+''',' from Patients P 
join Identifiers I on p.Id= I.PatientId
where CreatedBy = 'Data Migration' or LastModifiedBy = 'Data Migration'`

2. Now find the missing messages by runnning the bewlo in Data migration DB

 `SELECT *
  FROM [MHIP_Data_Migration_TEST].[dbo].[Patient] where IsMigrated = 1
  and NHI not in()`