link: https://www.youtube.com/watch?v=xfAJfKDwdIA

<img width="896" alt="image" src="https://github.com/user-attachments/assets/c9727ef4-4755-4e8a-8aba-d2a834946840" />

Typical known services: 
DMS, replication instance, source as RDS, target as Kinesis data stream, DMS task which automatically captures the changes and [usjh to Kinesis data stream.

loaded data to RDS:-

<img width="960" alt="image" src="https://github.com/user-attachments/assets/e5f5bfd9-9205-415f-bbae-29fdd32d9186" />

DMS configuration below:-

<img width="763" alt="image" src="https://github.com/user-attachments/assets/712d7a0e-9678-4da0-9a93-4cfa647e0cb5" />

in DMS task, choose: _**Migrate existing data and replicate ongoing changes**_

select schema, table_name for the stream.



Code : https://github.com/puneet3663/AWS/blob/main/reading_from_kinesis.py





