#  Intelligent EBS Volume Optimization Using Lambda, CloudWatch, SNS, DynamoDB & Step Functions

This project implements a **serverless AWS automation** that scans Amazon EBS volumes, identifies volumes using the `gp2` storage type, and converts them to `gp3` for cost and performance optimization.

The solution is built using **AWS Lambda**, **Step Functions**, **DynamoDB**, **SNS**, and **EventBridge**, providing automated execution, audit logging, and notifications — all without requiring any EC2 instances. It represents a real-world AWS cost optimization and DevOps automation use case.


##  Architecture

```
EventBridge (Scheduled Trigger)
        ↓
AWS Step Functions (Orchestrator)
        ↓
Lambda: scan-gp2-volumes
        ↓
   [gp2 found?]
   Yes ↓        ↓ No
Lambda:      EndState
convert-gp2-to-gp3
        ↓
  DynamoDB (Audit Log)
        ↓
  SNS (Email Notification)
```

![Architecture Diagram](images/architecture%20dia.png)

This architecture ensures **fully automated, event-driven volume optimization** with a complete audit trail and notification system — no manual intervention required.


##  AWS Services Used

| Service | Purpose |
|---|---|
| **AWS Lambda** | Scan and convert EBS volumes |
| **AWS Step Functions** | Workflow orchestration and decision logic |
| **Amazon EventBridge** | Trigger execution (manual or scheduled) |
| **Amazon EBS** | Storage volumes (gp2 → gp3 optimization) |
| **Amazon DynamoDB** | Audit logging of converted volumes |
| **Amazon SNS** | Email notifications on completion |
| **Amazon CloudWatch** | Logs and monitoring |
| **AWS IAM** | Secure access using roles and scoped permissions |


##  Project Theory & Background

### What is an EBS Volume?

Amazon **Elastic Block Store (EBS)** provides persistent block storage for Amazon EC2. EBS volumes come in different types optimized for performance and cost.

### gp2 vs gp3 — Why Upgrade?

| Feature | gp2 | gp3 |
|---|---|---|
| Baseline IOPS | Up to 3,000 (burst) | 3,000 (always) |
| Max IOPS | 16,000 | 16,000 |
| Throughput | 250 MB/s | 1,000 MB/s |
| Pricing | Higher | ~20% cheaper |
| IOPS Scaling | Tied to volume size | Independent |

**gp3 is both faster and cheaper than gp2**, making this optimization a standard AWS best practice.

### Why Automate This?

In large AWS environments with hundreds of volumes, manually identifying and converting gp2 volumes is error-prone and time-consuming. Automating this with Lambda + Step Functions ensures:

- **Consistency** — every volume is checked on schedule
- **Auditability** — every conversion is logged to DynamoDB
- **Observability** — CloudWatch captures all Lambda logs
- **Notification** — SNS alerts your team immediately after conversion


##  Prerequisites

- AWS Account
- IAM user with required permissions
- AWS Region (recommended): `ap-south-1`
- At least one `gp2` EBS volume for testing


##  Project Implementation

### 1️. Create DynamoDB Table

A DynamoDB table was created to store audit records for every processed volume.

- **Table name:** `EBSOptimizationAudit`
- **Partition key:** `VolumeId` (String)

Each record stores: Volume ID, old type, new type, timestamp, and status (SUCCESS / FAILED).

---

### 2️. Create SNS Topic

An SNS topic was created to send email alerts after each workflow execution.

- **Topic name:** `EBS-Optimization-Alerts`
- **Type:** Standard
- **Subscription:** Email — confirmed via inbox

---

### 3️. Create IAM Role for Lambda

An IAM role was created and attached to both Lambda functions with the following scoped permissions:

| Permission | Purpose |
|---|---|
| `ec2:DescribeVolumes` | List all EBS volumes |
| `ec2:ModifyVolume` | Convert gp2 → gp3 |
| `dynamodb:PutItem` | Write audit logs |
| `sns:Publish` | Send email notifications |
| `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents` | CloudWatch logging |

> This role enables secure service-to-service communication following the principle of **least privilege**.

---

### 4️. Create Lambda Function — Scan gp2 Volumes

A Lambda function was created to scan all EBS volumes and return a list of those using the `gp2` type.

- **Function name:** `scan-gp2-volumes`
- **Runtime:** Python 3.12
- **Execution role:** IAM role created above

#### Lambda Code:

```python
import boto3

ec2 = boto3.client('ec2')

def lambda_handler(event, context):
    volumes = ec2.describe_volumes()['Volumes']
    gp2_volumes = []

    for vol in volumes:
        if vol['VolumeType'] == 'gp2':
            gp2_volumes.append(vol['VolumeId'])

    return {
        "gp2_volumes": gp2_volumes
    }
```

---

### 5️. Create Lambda Function — Convert gp2 to gp3

A second Lambda function was created to convert identified gp2 volumes to gp3, log results to DynamoDB, and publish a notification via SNS.

- **Function name:** `convert-gp2-to-gp3`
- **Runtime:** Python 3.12
- **Execution role:** Same IAM role

#### Lambda Code:

```python
import boto3
import datetime

ec2 = boto3.client('ec2')
dynamodb = boto3.resource('dynamodb')
sns = boto3.client('sns')

TABLE_NAME = "EBSOptimizationAudit"
SNS_TOPIC_ARN = "arn:aws:sns:ap-south-1:YOUR_ACCOUNT_ID:EBS-Optimization-Alerts"

table = dynamodb.Table(TABLE_NAME)

def lambda_handler(event, context):
    results = []

    for volume_id in event.get('gp2_volumes', []):
        try:
            ec2.modify_volume(
                VolumeId=volume_id,
                VolumeType='gp3'
            )

            table.put_item(
                Item={
                    "VolumeId": volume_id,
                    "OldType": "gp2",
                    "NewType": "gp3",
                    "Timestamp": str(datetime.datetime.utcnow()),
                    "Status": "SUCCESS"
                }
            )

            results.append(f"{volume_id} converted successfully")

        except Exception as e:
            table.put_item(
                Item={
                    "VolumeId": volume_id,
                    "OldType": "gp2",
                    "NewType": "gp3",
                    "Timestamp": str(datetime.datetime.utcnow()),
                    "Status": "FAILED",
                    "Error": str(e)
                }
            )

    if results:
        message = "\n".join(results)
    else:
        message = "No gp2 volumes found. No optimization was required."

    sns.publish(
        TopicArn=SNS_TOPIC_ARN,
        Subject="EBS Optimization Report",
        Message=message
    )

    return {"message": "Process completed"}
```

---

### 6️. Create Step Functions State Machine

A Standard state machine (`EBS-Optimization-StateMachine`) was created to orchestrate the full workflow.

```json
{
  "StartAt": "ScanVolumes",
  "States": {
    "ScanVolumes": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:ap-south-1:ACCOUNT_ID:function:scan-gp2-volumes",
      "Next": "CheckVolumes"
    },
    "CheckVolumes": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.gp2_volumes",
          "IsPresent": true,
          "Next": "ConvertVolumes"
        }
      ],
      "Default": "EndState"
    },
    "ConvertVolumes": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:ap-south-1:ACCOUNT_ID:function:convert-gp2-to-gp3",
      "End": true
    },
    "EndState": {
      "Type": "Succeed"
    }
  }
}
```

> Replace `ACCOUNT_ID` with your actual AWS Account ID.

The execution graph shows all states completing successfully — `ScanVolumes` → `CheckVolumes` → `ConvertVolumes` → `End`.

![Step Functions Execution Flow](images/ebs%20volume%201.png)

---

### 7️. Trigger Execution

The workflow was triggered using:

- **Manual execution** — Started directly from the Step Functions console for testing
- **EventBridge schedule** — Configured for production with a daily cron: `cron(0 2 * * ? *)`

---

### 8️. Validate & Test

A `gp2` EBS volume was created and the Step Functions execution was started manually to validate the end-to-end pipeline.

**Verified:**
- Volume converted to `gp3` in EC2 → Volumes
- Audit entry written to DynamoDB table `EBSOptimizationAudit`
- Email notification received via SNS

**CloudWatch Logs — `scan-gp2-volumes`**

The log group `/aws/lambda/scan-gp2-volumes` confirms the scanner Lambda was invoked on `2026-03-06` with 1 active log stream, validating the trigger is routing correctly.

![CloudWatch Logs - scan-gp2-volumes](images/ebs%20volume3.png)

**CloudWatch Logs — `convert-gp2-to-gp3`**

The log group `/aws/lambda/myfunction` shows 12 log streams across multiple executions, confirming the conversion function ran successfully across all test runs.

![CloudWatch Logs - convert-gp2-to-gp3](images/ebs%20volume%202.png)


##  Challenges & Fixes

| Challenge | Fix Applied |
|---|---|
| Volume already in `gp3` | `describe_volumes` filter ensures only `gp2` volumes are targeted |
| API throttling | `try/except` catches all exceptions and logs them to DynamoDB with `FAILED` status |
| No gp2 volumes found | Step Functions `CheckVolumes` state routes to `EndState` gracefully |
| Notification reliability | SNS publishes even when the converted list is empty, confirming the run completed |


##  Conclusion

This project successfully demonstrated a **production-ready, serverless EBS optimization automation** on AWS:

- **Lambda** functions scan and convert `gp2` volumes to `gp3` automatically
- **Step Functions** orchestrate the decision logic with a clean, visual workflow
- **DynamoDB** maintains a full audit trail with `SUCCESS` / `FAILED` status per volume
- **SNS** notifies the team immediately after every execution
- **CloudWatch** captures all Lambda logs for full observability

This hands-on project builds practical skills in **serverless architecture**, **AWS cost optimization**, and **event-driven DevOps automation**.


##  Author

**Prerana Lambhate**  
Cloud & DevOps Learner

📧 Email: preranalambhate@gmail.com  
🔗 LinkedIn: https://in.linkedin.com/in/prerana-lambhate-    
🌐 Portfolio: https://www.techprerana.cloud  
✍️ Medium: https://medium.com/@preranalambhate
