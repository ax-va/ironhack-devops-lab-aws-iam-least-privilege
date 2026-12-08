# Submission

Fork URL: https://github.com/ax-va/ironhack-devops-lab-aws-iam-least-privilege

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste your 7-row table from the "become Sam" part: action, your prediction, what actually happened.

**Your answer:**
| # | Action | Prediction | Actual Result |
|---|---|---|---|
| 1 | Open EC2 Instances | Allowed | Allowed. Successfully listed 10 EC2 instances. |
| 2 | Launch EC2 instance | Denied | Denied. Missing `ec2:CreateSecurityGroup` permission. |
| 3 | Open S3 bucket list | Denied | Denied. Missing `s3:ListAllMyBuckets` permission. |
| 4 | Open Uploads Bucket directly | Allowed | Allowed. Successfully opened the uploads bucket. |
| 5 | Upload and download a file | Allowed | Allowed. Successfully uploaded and downloaded a file. The file content remained unchanged. |
| 6 | Open Finance Bucket | Denied | Denied. Missing `s3:ListBucket` permission for the finance bucket. |
| 7 | Open IAM Users | Denied | Denied. Missing `iam:ListUsers` permission. |

### Q2. Paste the full AccessDenied error Sam got when launching an instance. Which part tells you *why* the action was denied? Rewrite it in your own words.

**Your answer:**

Instance-Start fehlgeschlagen
You are not authorized to perform this operation. User: arn:aws:iam::686699774218:user/sam-intern-dev-delorian is not authorized to perform: ec2:CreateSecurityGroup on resource: arn:aws:ec2:us-east-1:686699774218:vpc/vpc-0c191489f702038c7 because no identity-based policy allows the ec2:CreateSecurityGroup action. Go to https://us-east-1.console.aws.amazon.com/iam/home?region=us-east-1#/authorization-details/20ewy6j2bqzh7h351jqq00jrg for complete details, or call the GetRequestAuthorizationDetails API with the following authorization id: 20ewy6j2bqzh7h351jqq00jrg. Encoded authorization failure message: HIoCAPYVi2FbCsLYmKR5xreN8EVC7X6OnAhT91rH5XaZtDlKgtV9hChV_gf7kyWGcig7_oWdqTJmF3d9bz0Ii8mdepcPRxIEnw3a5JXuAErirzKNlyreJ51EypaE562hUhL1wiHQ1isusQEAytVXwskEQcBhVp9uPMswGYI2USVro_ze-w253FrC4Oo5Btscd7kEKZzAerxii0u4r-Dv_VTRcQM4hd9_jEiIRCXa2xI-ur3qoYqr9bFwmwoeP5Nz-KTn6SHUmisAXJkr8Ee8loQMBThRxU_8-e7jzSHZpO3vNdxVYW42ggSF9zqhoJ402f-bjTSjVt4BbkertvKS6NBo2zqPakuYtx40xGxFZRpfSB1V-cyWxrPXroV39hWEMkhqD-k06MYLue2UikpgwxDLJ0quB-7Mn-NGq6vgeL_l-FKJll7NJwYRCKfnsFxak6eE1m1jpRkRR9fZ8klLVYMWjyQNb-L1SdJBR-iqhZZmFe_rcJKDwKR6LrYGjRof1koMcsUUEu3_tVZBn5LvkYib97ohSQem024suDv-ION9gUmTb8zw11jsXmBL50Uwg6eq0gzu8NWsqYrQhYqJquHBYuBKXggmK-2NeIMDgw0

*The part that explains why the action was denied:*

> because no identity-based policy allows the ec2:CreateSecurityGroup action.

*Explanation:*

- Sam cannot launch an EC2 instance because his IAM policy only allows read-only EC2 operations (`ec2:Describe*`). 
- During the instance launch process, AWS attempted to create a security group. 
- Since Sam's policy does not grant the `ec2:CreateSecurityGroup` permission, AWS denied the request.

This is an implicit deny, not an explicit deny.

*CloudTrail evidence:*

```json
{
  "eventName": "RunInstances",
  "errorCode": "Client.UnauthorizedOperation",
  "errorMessage": "You are not authorized to perform this operation. User: arn:aws:iam::[REDACTED]:user/sam-intern-dev-delorian is not authorized to perform: ec2:RunInstances on resource: arn:aws:ec2:us-east-1:[REDACTED]:instance/* because no identity-based policy allows the ec2:RunInstances action. [Encoded authorization failure message omitted]",
  "userIdentity": {
    "userName": "sam-intern-dev-delorian"
  }
}
```

- CloudTrail confirms that Sam attempted to launch an EC2 instance, 
but the request was denied because no identity-based policy allowed the `ec2:RunInstances` action.
- This is an implicit deny.

**The part that explains why the action was denied:**

> because no identity-based policy allows the ec2:CreateSecurityGroup action.

**Explanation in my own words:**

Sam cannot launch an EC2 instance because his IAM policy only allows read-only EC2 operations (`ec2:Describe*`). During the instance launch process, AWS attempted to create a security group. Since Sam's policy does not grant the `ec2:CreateSecurityGroup` permission, AWS denied the request.

This is an implicit deny, not an explicit deny.

### Q3. You found Sam's leaked key at 14:05. List, in order, the first four things you would do and explain why you deactivate before you delete.

**Your answer:**

1. Immediately deactivate the compromised access key to prevent further unauthorized use.
2. Check the key's last usage time, AWS service and Region.
3. Investigate CloudTrail logs to identify unauthorized activity and determine the scope of the incident.
4. Delete the compromised access key after preserving the relevant evidence.

- I would deactivate the key before deleting it because deactivation prevents further use 
while preserving the key's metadata for investigation. 
- Deactivation is reversible, whereas deletion is permanent.

### Q4. **Tear down.** Paste the output of `./teardown-check.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

```console
$ aws sts get-caller-identity
{
    "UserId": "***",
    "Account": "***",
    "Arn": "***/dev-delorian"
}
```

```console
$ ./teardown-check.sh
Checking account 686699774218, handle dev-delorian
PASS  IAM user sam-intern-dev-delorian is deleted
PASS  IAM group Clippy-Developers-dev-delorian is deleted
PASS  customer managed policy ClippyDeveloperPolicy-dev-delorian is deleted
PASS  no S3 bucket clippy-uploads-dev-delorian-NNNN is left
PASS  no S3 bucket clippy-finance-dev-delorian-NNNN is left

TEARDOWN VERIFIED (5/5) in account 686699774218
```
