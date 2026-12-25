# IAM Home Alone — TryHackMe Writeup

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-AWS%20Cloud%20Security-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Challenge Information

- **Event:** Advent of Cyber 2026
- **Day:** 23
- **OS:** AWS Cloud Environment
- **Category:** Cloud Security, IAM & Privilege Escalation
- **Tools:** AWS IAM, AWS STS, Amazon S3, AWS Lambda, AWS Management Console

## Enumeration & Investigation

- Generated the AWS lab environment through TryHackMe.
- Accessed the AWS Management Console using the provided credentials.
- Navigated to AWS Identity and Access Management (IAM).
- Enumerated IAM users and identified six users in the account.
- Examined the attached policies of the temporary IAM user.
- Identified the `sts:AssumeRole` permission.
- Investigated IAM roles and their associated permission policies.
- Identified the first role, `PowerPlantAuditRole`.
- Examined the role's permissions and trust relationships.
- Investigated the Amazon S3 vault and its stored objects.
- Retrieved the access code from `password.txt`.
- Examined `ops-access.txt` and identified the second role, `PowerPlantOpsRole`.
- Investigated the AWS Lambda function named `PowerPlantUnlock`.
- Examined the function's expected input format.
- Verified the Power Plant unlock operation within the authorised lab.

## Useful AWS Concepts

**IAM Users**

IAM users represent identities within an AWS account and can be assigned permissions through policies.

**IAM Roles**

IAM roles provide temporary permissions to trusted identities through role assumption.

**STS AssumeRole**

The AWS Security Token Service operation `sts:AssumeRole` allows an authorised identity to obtain temporary credentials for another role.

**Amazon S3**

Amazon S3 is an object storage service used to store files and other data.

**AWS Lambda**

AWS Lambda executes code in response to events without requiring the user to manage servers.

## Useful Commands

**Check the active AWS identity:**

```bash
aws sts get-caller-identity
```

**List S3 buckets available to the active identity:**

```bash
aws s3 ls --region us-east-1
```

**List objects in an authorised bucket:**

```bash
aws s3 ls s3://BUCKET_NAME/ --region us-east-1
```

**Check AWS CLI configuration:**

```bash
aws configure list
```

## Answers

### Task 1 – Introduction

| Question | Answer |
|---|---|
| Deploy the AWS environment. | `No answer needed` |

### Task 2 – Enumeration

| Question | Answer |
|---|---|
| How many IAM users are there in total in this account? | `6` |

### Task 3 – Finding a Way

| Question | Answer |
|---|---|
| What is the name of the first role you found? | `PowerPlantAuditRole` |

### Task 4 – Escalation

| Question | Answer |
|---|---|
| What is the access code found inside the vault? | `TechoWasHere99` |
| What is the name of the second role found in the vault file? | `PowerPlantOpsRole` |

### Task 5 – Unlocking the Power Plant

| Question | Answer |
|---|---|
| Complete the Power Plant unlock operation. | `Completed` |

## Key Learning

- AWS Cloud Security
- IAM user enumeration
- IAM permission policies
- IAM role assumption
- AWS STS
- Trust relationships and permissions boundaries
- Amazon S3 bucket and object investigation
- AWS Lambda function investigation
- Cloud identity and access management
- Least privilege principle
- Cloud privilege escalation analysis
- AWS security misconfiguration detection

## Defensive Measures

- Apply the principle of least privilege to IAM users and roles.
- Regularly audit IAM policies and trust relationships.
- Avoid storing reusable credentials in plaintext S3 objects.
- Restrict role assumption to explicitly trusted identities.
- Monitor unusual S3 object access.
- Restrict Lambda invocation permissions.
- Validate Lambda event inputs.
- Monitor AWS activity through CloudTrail.
- Review temporary and unused IAM accounts.

## Achievement

**Room:** IAM Home Alone  
**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 23

**Status:** Completed
