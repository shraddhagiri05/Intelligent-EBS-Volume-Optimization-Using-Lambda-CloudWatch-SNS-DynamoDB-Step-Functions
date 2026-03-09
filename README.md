# Intelligent-EBS-Volume-Optimization-Using-Lambda-CloudWatch-SNS-DynamoDB-Step-Functions

# Introduction
This project implements a serverless AWS automation that scans Amazon EBS volumes, identifies volumes using the gp2 storage type, and converts them to gp3 for cost and performance optimization.

 The solution is built using AWS Lambda, Step Functions, DynamoDB, SNS, and EventBridge, providing automated execution, audit logging, and notifications without requiring any EC2 instances. It represents a real-world AWS cost optimization and DevOps automation use case.
![](./Img/EBS%20Volume%20img.png)

# Tools & AWS Services Used
AWS Lambda – Scan and convert EBS volumes

AWS Step Functions – Workflow orchestration and decision logic

Amazon EventBridge – Trigger execution (manual or scheduled)

Amazon EBS – Storage volumes (gp2 → gp3 optimization)

Amazon DynamoDB – Audit logging

Amazon SNS – Email notifications

Amazon CloudWatch – Logs and monitoring

AWS IAM – Secure access using roles and scoped permissions

# Prerequisites

AWS Account

IAM user with required permissions

AWS Region (recommended): ap-south-1

At least one gp2 EBS volume for testing

# Steps to Execute the Project

## Step 1: Create DynamoDB Table


Open DynamoDB

Click Create table

Configure:

Table name: EBSOptimizationAudit

Partition key: VolumeId (String)

Create the table

This table stores audit records for each processed volume.

## Step 3: Create IAM Role for Lambda

Create an IAM role for Lambda with permissions to:

Describe and modify EBS volumes

Write items to DynamoDB

Publish messages to SNS

Write logs to CloudWatch

This role enables secure service-to-service communication.

## Step 4: Create Lambda Function – Scan gp2 Volumes

Function name: scan-gp2-volumes

Runtime: Python 3.12

Execution role: IAM role created above

## Lambda Code (Scan gp2 volumes):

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

## Step 5: Create Lambda Function – Convert gp2 to gp3

Function name: convert-gp2-to-gp3

Runtime: Python 3.12

Execution role: Same IAM role

## Lambda Code (Convert, Log & Notify):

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

## Step 6: Create Step Functions State Machine

Open AWS Step Functions

Create a Standard state machine

Use the following definition

## Step Functions Definition:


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


## Step 7: Trigger Execution

You can trigger the workflow using:

Manual execution (recommended for testing)

EventBridge schedule (e.g., daily at 2 AM for production)

## Step 8: Test the Project

Create a gp2 EBS volume

Start the Step Functions execution manually

## Verify:
Volume is converted to gp3

Audit entry is created in DynamoDB

Email notification is received via SNS

## Summary
This project delivers a production-ready, serverless automation to optimize Amazon EBS storage costs by converting gp2 volumes to gp3. It follows AWS best practices for security, observability, automation, and error handling, making it suitable for real-world DevOps and cloud engineering environments.
