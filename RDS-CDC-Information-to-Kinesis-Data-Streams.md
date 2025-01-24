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


Run the below code on any EC2 machine which will show real time data coming to the kinesis stream. only 10 records will be shown as of now.
Code : https://github.com/puneet3663/AWS/blob/main/reading_from_kinesis.py


---
_**You can process Kinesis data stream using Glue as well**_

<img width="461" alt="image" src="https://github.com/user-attachments/assets/6b10ff4d-7f10-485e-a8c0-d7c49beece6a" />




