# Experiment 5 – Auditing Cloud Activity Using AWS CloudTrail
## Name: Bharanika A S
## Reg no : 212224040048
## Objective

To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

## Requirements

- AWS Account
- Web Browser
- Internet Connection
- Amazon S3 Access
- AWS CloudTrail

## Procedure

### Part A – Access AWS CloudTrail

1. Log in to the AWS Management Console.
2. Search for CloudTrail in the AWS search bar.
3. Open AWS CloudTrail.
4. Navigate to Event History.
5. Review the recorded AWS activities.
<img width="1847" height="1107" alt="5 1" src="https://github.com/user-attachments/assets/c72f28e7-17f8-46a6-84cf-cf77b7e3e658" />
<img width="1862" height="961" alt="5 2" src="https://github.com/user-attachments/assets/684b65b0-c824-4ef0-a5f8-518a87f32545" />



### Part B – Analyze the First CloudTrail Event

1. Navigate to CloudTrail → Event History.
2. Search for the `CreateBucket` event.
3. Open the event details.
4. Examine the recorded event information and JSON record.
5. Record the important event details.
<img width="1892" height="872" alt="5 3" src="https://github.com/user-attachments/assets/8ac1583a-722b-4d53-b022-e1e910350dc0" />


#### Observations

| Parameter | Observation |
|---|---|
| Event Time | December 2, 2026, 08:59:10 (UTC+05:30) |
| User Name | root |
| Event Name | CreateBucket |
| Event Source | s3.amazonaws.com |
| AWS Region | ap-south-1 |
| Read-only | false |
| Error Code | - |
| Activity | S3 bucket creation |

### Part C – Analyze the Second CloudTrail Event

1. Return to CloudTrail → Event History.
2. Search for the `AutomatedDefaultVpcCreation` event.
3. Open the event details.
4. Examine the recorded event information and JSON record.
5. Record the important event details.

<img width="1771" height="1042" alt="5 4" src="https://github.com/user-attachments/assets/1230f0cb-3fac-42bd-8369-08dfa45694fc" />


#### Observations

| Parameter | Observation |
|---|---|
| Event Time | December 2, 2026, 09:01:05 (UTC+05:30) |
| User Name | - |
| Event Name | AutomatedDefaultVpcCreation |
| Event Source | ec2.amazonaws.com |
| AWS Region | ap-south-1 |
| Read-only | false |
| Error Code | - |
| Activity | Automated default VPC creation |


### Part D – Compare the Events

| Parameter | Event 1 | Event 2 |
|---|---|---|
| Event Time | 08:59:10 | 09:01:05 |
| User Name | root | - |
| Event Name | CreateBucket | AutomatedDefaultVpcCreation |
| Event Source | s3.amazonaws.com | ec2.amazonaws.com |
| AWS Region | us-east-1 | us-east-1 |
| Read-only | false | false |
| Error Code | - | - |
| Activity | S3 bucket creation | Automated VPC creation |

### Part E – Security Audit Analysis

**1. WHO?**

Event 1: The activity was associated with the root user identity.

Event 2: The username is not displayed. The event record identifies Amazon EC2 as the invoking service.

**2. WHAT?**

Event 1: An S3 bucket creation operation was performed.

Event 2: An automated default VPC creation operation was recorded.

**3. WHEN?**

CreateBucket: December 2, 2026, at  08:59:10.

AutomatedDefaultVpcCreation: December 2, 2026, at 09:01:05

**4. WHERE?**

Both events occurred in the AWS Region `us-east-1` (US East – N. Virginia).

**5. RESULT?**

Both events show `-` as the error code, indicating that no error code was recorded.

Both events have Read-only set to `false`, meaning they were write operations that involved changes to AWS resources.

### Part F – Final Audit Table

| Event Time | User | Event Name | Service | Region | Read-only | Result | Activity |
|---|---|---|---|---|---|---|---|
| 08:59:10| root | CreateBucket | Amazon S3 | us-east-1 | false | No error recorded | S3 bucket creation |
| 09:01:05| - | AutomatedDefaultVpcCreation | Amazon EC2 | us-east-1 | false | No error recorded | Automated VPC creation |


## Result

Successfully audited AWS cloud activities using AWS CloudTrail Event History. The CreateBucket and AutomatedDefaultVpcCreation events were examined based on event time, user identity, event name, event source, AWS Region, read-only status, and error status.

The experiment demonstrated how AWS CloudTrail provides an audit trail for monitoring, accountability, and investigation of cloud activities.
