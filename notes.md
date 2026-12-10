### Part 1: Recon

```console
$ .lab/handle.sh
dev-delorian
```

Q1: What does the dashboard say about MFA on the root user and root access keys? 
Why do these two checks matter more than any other?

- The IAM dashboard shows that MFA is enabled for the root user. 
- However, the status of root access keys is not displayed. 
- These checks are critical because the root user has unrestricted access to the AWS account. 
- MFA helps protect the root login, 
while avoiding root access keys reduces the risk of account compromise through stolen credentials.

Q2: If you are logged in as an IAM user or SSO role today, 
why is that already better than using the root user for daily work?

- An IAM user or SSO role can have limited permissions based on the principle of least privilege. 
- This reduces the risk of accidental changes and limits the blast radius if credentials are compromised. 
- The root user should only be used for tasks that specifically require root access.

### Part 2: Build a group, a policy, two buckets

#### Create Uploads Bucket

S3 -> "Bucket erstellen" -> clippy-uploads-dev-delorian-0042

#### Create Finance Bucket

-> clippy-finance-dev-delorian-0042 

#### Create and upload test files

```console
$ printf 'Clippy developer test file\n' > /tmp/clippy-upload.txt
$ printf 'Clippy confidential finance test file\n' > /tmp/clippy-finance.txt
```

```console
$ cat /tmp/clippy-upload.txt
Clippy developer test file
$ cat /tmp/clippy-finance.txt
Clippy confidential finance test file
```

#### The developer group

Empty group created: Clippy-Developers-dev-delorian

#### The policy: what does a Clippy developer need?

IAM -> Richtlinien -> "Richtlinie erstellen" -> "EC2"

"Visualisierung"

"Liste" -> DescribeInstances

"Ressourcen" -> "Alle"

"JSON" -> (`"Action": "ec2:DescribeInstances"` -> `"Action": "ec2:Describe*"`)

"Weitere Berechtigungen hinzufügen" -> "S3"

"Liste" ->	"ListBucket"

"Lesen" -> "GetBucketLocation"

"Ressourcen" -> "Spezifisch" -> "bucket" -> "ARN hinzufügen" -> "arn:aws:s3:::clippy-uploads-dev-delorian-0042"

```json
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "VisualEditor0",
			"Effect": "Allow",
			"Action": "ec2:Describe*",
			"Resource": "*"
		},
		{
			"Sid": "VisualEditor1",
			"Effect": "Allow",
			"Action": [
				"s3:ListBucket",
				"s3:GetBucketLocation"
			],
			"Resource": "arn:aws:s3:::clippy-uploads-dev-delorian-0042"
		}
	]
}
```

"Weitere Berechtigungen hinzufügen" -> "S3"

"Lesen" -> "GetObject"

"Schreiben" -> "PutObject"

"Schreiben" -> "DeleteObject"

"Ressourcen" -> "Spezifisch" -> "bucket" -> "ARN hinzufügen" -> "object" -> "arn:aws:s3:::clippy-uploads-dev-delorian-0042/*"

```json
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "VisualEditor0",
			"Effect": "Allow",
			"Action": "ec2:Describe*",
			"Resource": "*"
		},
		{
			"Sid": "VisualEditor1",
			"Effect": "Allow",
			"Action": [
				"s3:ListBucket",
				"s3:GetBucketLocation"
			],
			"Resource": "arn:aws:s3:::clippy-uploads-dev-delorian-0042"
		},
		{
			"Sid": "VisualEditor2",
			"Effect": "Allow",
			"Action": [
				"s3:PutObject",
				"s3:GetObject",
				"s3:DeleteObject"
			],
			"Resource": "arn:aws:s3:::clippy-uploads-dev-delorian-0042/*"
		}
	]
}
```

"Weitere Berechtigungen hinzufügen" -> "Secrets Manager"

"Lesen" -> "GetSecretValue"

"Lesen" -> "DescribeSecret"

"Ressourcen" -> "Spezifisch" -> "Secret" -> "arn:aws:secretsmanager:*:*:secret:clippy/*"

```json
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "VisualEditor0",
			"Effect": "Allow",
			"Action": "ec2:Describe*",
			"Resource": "*"
		},
		{
			"Sid": "VisualEditor1",
			"Effect": "Allow",
			"Action": [
				"secretsmanager:GetSecretValue",
				"secretsmanager:DescribeSecret",
				"s3:ListBucket",
				"s3:GetBucketLocation"
			],
			"Resource": [
				"arn:aws:s3:::clippy-uploads-dev-delorian-0042",
				"arn:aws:secretsmanager:*:*:secret:clippy/*"
			]
		},
		{
			"Sid": "VisualEditor2",
			"Effect": "Allow",
			"Action": [
				"s3:PutObject",
				"s3:GetObject",
				"s3:DeleteObject"
			],
			"Resource": "arn:aws:s3:::clippy-uploads-dev-delorian-0042/*"
		}
	]
}
```

"Weitere Berechtigungen hinzufügen" -> "CloudWatch Logs"

"Schreiben" -> "CreateLogGroup"

"Schreiben" -> "CreateLogStream"

"Schreiben" -> "PutLogEvents"

"Ressourcen" -> "Alle"

```json
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "VisualEditor0",
			"Effect": "Allow",
			"Action": [
				"logs:CreateLogStream",
				"ec2:Describe*",
				"logs:CreateLogGroup",
				"logs:PutLogEvents"
			],
			"Resource": "*"
		},
		{
			"Sid": "VisualEditor1",
			"Effect": "Allow",
			"Action": [
				"secretsmanager:GetSecretValue",
				"secretsmanager:DescribeSecret",
				"s3:ListBucket",
				"s3:GetBucketLocation"
			],
			"Resource": [
				"arn:aws:s3:::clippy-uploads-dev-delorian-0042",
				"arn:aws:secretsmanager:*:*:secret:clippy/*"
			]
		},
		{
			"Sid": "VisualEditor2",
			"Effect": "Allow",
			"Action": [
				"s3:PutObject",
				"s3:GetObject",
				"s3:DeleteObject"
			],
			"Resource": "arn:aws:s3:::clippy-uploads-dev-delorian-0042/*"
		}
	]
}
```

"Weitere Berechtigungen hinzufügen" -> "CloudWatch"

"Schreiben" -> "PutMetricData"

"Ressourcen" -> "Alle"

```json
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "VisualEditor0",
			"Effect": "Allow",
			"Action": [
				"ec2:Describe*",
				"logs:CreateLogStream",
				"cloudwatch:PutMetricData",
				"logs:CreateLogGroup",
				"logs:PutLogEvents"
			],
			"Resource": "*"
		},
		{
			"Sid": "VisualEditor1",
			"Effect": "Allow",
			"Action": [
				"secretsmanager:GetSecretValue",
				"secretsmanager:DescribeSecret",
				"s3:ListBucket",
				"s3:GetBucketLocation"
			],
			"Resource": [
				"arn:aws:s3:::clippy-uploads-dev-delorian-0042",
				"arn:aws:secretsmanager:*:*:secret:clippy/*"
			]
		},
		{
			"Sid": "VisualEditor2",
			"Effect": "Allow",
			"Action": [
				"s3:PutObject",
				"s3:GetObject",
				"s3:DeleteObject"
			],
			"Resource": "arn:aws:s3:::clippy-uploads-dev-delorian-0042/*"
		}
	]
}
```

Change for `VisualEditor2`:

`"Resource": "arn:aws:s3:::clippy-uploads-dev-delorian-0042/*"` -> `"Resource": "*"`

- I expected the validation panel to show a security warning after replacing the specific S3 resource ARN with "*". 
- However, the validation panel showed zero security findings, errors, warnings and suggestions.

- This demonstrates that a valid IAM policy does not necessarily follow the principle of least privilege. 
- AWS policy validation cannot detect every case of excessive permissions. 
- We must also review the permissions manually.

Undo the change.

"Weiter"

"Richtlinienname": "ClippyDeveloperPolicy-dev-delorian"

"Beschreibung": Least privilege permissions for Clippy developers.

"Tags": 
    - "Schlüssel": "student"
    - "Wert": "dev-delorian"

"Richtlinie erstellen"

#### Attach Policy to Group

"Clippy-Developers-dev-delorian" -> "Berechtigungen" -> "Berechtigungen hinzufügen" -> "ClippyDeveloperPolicy-dev-delorian"

#### Meet Sam

"IAM" -> "IAM-Benutzer" -> "Person hinzufügen" -> "sam-intern-dev-delorian"

Check: "Gewähren des Benutzerzugriffs auf die AWS-Managementkonsole – optional"

Check: "Ich möchte eine IAM-Person hinzufügen."

Check: "Benutzerdefiniertes Passwort"

Uncheck: "Personen müssen bei der nächsten Anmeldung ein neues Passwort erstellen – empfohlen"

"Weiter"

#### Add user to group

"Berechtigungsoptionen": "Person zur Gruppe hinzufügen"

"Personengruppen": "Clippy-Developers-dev-delorian"

"Weiter"

"Tags":
    - "student" -> "dev-delorian"
    - "Owner" -> "dev-delorian"
    - "Project" -> "clippy"

"Person hinzufügen"

#### Checkpoint: Verify permissions

#### Checkpoint & Think

Q1: Why is that the recommended pattern?

- Assigning permissions through groups makes access management easier, 
more consistent and easier to audit. 
- Instead of managing permissions for each user individually, 
we manage them centrally through the group.

Q2: What happens when you hire ten more interns, or when Sam moves to another team? 
Which of the three ways would you rather audit, and why?

- If we hire ten more interns, we can simply add them to the developer group. 
- If Sam moves to another team, we can remove him from the developer group and add him to the appropriate group.

- With directly attached policies or inline policies, 
we would need to manage permissions individually.

- I would prefer to audit group-based permissions 
because they are centralized, consistent and easier to maintain.

### Part 3: Prove it - become Sam

| # | Action | Prediction | Actual Result |
|---|---|---|---|
| 1 | Open EC2 Instances | Allowed | Allowed. Successfully listed 10 EC2 instances. |
| 2 | Launch EC2 instance | Denied | Denied. Missing `ec2:CreateSecurityGroup` permission. |
| 3 | Open S3 bucket list | Denied | Denied. Missing `s3:ListAllMyBuckets` permission. |
| 4 | Open Uploads Bucket directly | Allowed | Allowed. Successfully opened the uploads bucket. |
| 5 | Upload and download a file | Allowed | Allowed. Successfully uploaded and downloaded a file. The file content remained unchanged. |
| 6 | Open Finance Bucket | Denied | Denied. Missing `s3:ListBucket` permission for the finance bucket. |
| 7 | Open IAM Users | Denied | Denied. Missing `iam:ListUsers` permission. |

Q1: Why can Sam use the uploads bucket but not even list all buckets? 
What single action would you have to add to fix the bucket list, and what would that leak?

- Sam can access the uploads bucket because his IAM policy allows specific S3 actions on that bucket.
- However, he cannot list all buckets because his policy does not include `s3:ListAllMyBuckets`. 
- Adding this permission would expose the names of other buckets in the AWS account, even though Sam would not automatically gain access to their contents.

Q2: Does making the console "feel nice" ever conflict with least privilege? 
Where would you draw the line?

- Yes. The AWS Console may require additional permissions to display information 
that a user does not actually need. 
- I would grant only the permissions necessary to perform the user's job, 
rather than adding unnecessary permissions just to remove console warnings.

### Part 4: Exhibit B - the leaked key

#### Create Access Key for Sam.

Two AWS recommendations:

- AWS recommends using AWS CLI v2 with the `aws login` command to authenticate 
using existing console credentials, 
or using `AWS CloudShell`, a browser-based CLI, to execute AWS commands 
without creating long-lived access keys.

#### Check Last Used

- The Last used field shows "keine", meaning that no usage of the access key has been recorded. 
- If the key had been abused, AWS could show the last usage time, 
the AWS service accessed and the Region. 
- This information could help investigate the security incident.

#### Deactivate the Access Key

- I would deactivate the access key first to immediately prevent further unauthorized use 
while preserving its metadata for investigation. 
- Deactivation is reversible, whereas deletion is permanent. 
- After completing the investigation, I would delete the compromised key.

#### Access Advisor

Q: How would you tighten the policy?

- According to Access Advisor, Sam accessed or attempted to access 
Amazon EC2, Amazon S3 and Amazon CloudWatch today. 
- No access was recorded for Amazon CloudWatch Logs or AWS Secrets Manager. 
- I would review the unused permissions and remove them 
if they are not required for Sam's job. 
- However, I would not remove permissions solely 
because they have not been used during a short observation period.

#### Delete the Access Key

### Part 5: Exhibit C - what did Sam do?

"CloudTrail" -> "Ereignisverlauf" -> "Suchattribute" -> "Benutzername" -> "sam-intern-dev-delorian"

#### Analyze JSON records

- The `ConsoleLogin` event for Sam was not found in `us-east-1` or `eu-central-1`. 
- I could not check `eu-north-1` because an identity-based policy explicitly denies
 the `cloudtrail:LookupEvents` action in that Region.

#### RunInstances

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

#### CreateUser

- The `CreateUser` event shows that `dev-delorian` created the IAM user `sam-intern-dev-delorian`. 
- The `userIdentity.userName` field identifies the actor, 
while the `sourceIPAddress` field identifies the source IP address of the request.

#### CreateAccessKey

- The `CreateAccessKey` event confirms that `dev-delorian` created an access key for `sam-intern-dev-delorian`. 
- The `userIdentity.userName` field identifies who performed the action, 
and the `sourceIPAddress` field identifies where the request originated.

### Part 5

Q: CloudTrail Event history only keeps 90 days and only management events. 
What would you configure to keep logs for a year, 
and where should they be stored so even an administrator cannot quietly delete them?

- I would configure a multi-Region CloudTrail trail to deliver logs to 
a dedicated S3 bucket in a separate security account. 
- I would configure a retention period of at least one year 
and enable S3 Object Lock in Compliance mode to prevent administrators 
from deleting or modifying protected log versions before the retention period expires.
- I would also enable CloudTrail log file integrity validation.

### Teardown

#### Delete IAM User

#### Delete IAM Group

#### Delete IAM Policy

#### Empty and delete Uploads Bucket

#### Teardown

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





