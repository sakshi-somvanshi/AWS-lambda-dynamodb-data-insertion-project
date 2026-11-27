# AWS Lambda DynamoDB Data Insertion

A serverless AWS project that demonstrates how to insert user data into Amazon DynamoDB using AWS Lambda, Python, and IAM least-privilege permissions.

## Project Overview

This project demonstrates a serverless data insertion workflow using AWS Lambda and Amazon DynamoDB. The Lambda function receives user data through a test event and uses the DynamoDB `PutItem` operation to store the data in the `users` table.

IAM permissions are configured with the required `PutItem` action and restricted to the specific DynamoDB table using its ARN.

## AWS Services Used

- AWS Lambda
- Amazon DynamoDB
- AWS IAM

## Technologies Used

- Python 3.14
- Boto3
- JSON
- AWS Management Console

## Architecture

<p align="center">
  <img src="https://github.com/user-attachments/assets/0ec5f743-0d0e-45ee-b3ba-a1995a903879"
       alt="Serverless EC2 Instance Scheduler Architecture"
       width="850">
</p>

### Architecture Flow

**Test Event → AWS Lambda → Amazon DynamoDB**

**IAM Role → Provides PutItem permission to Lambda**

## DynamoDB Configuration

- **Table Name:** `users`
- **Partition Key:** `user_id`
- **Data Type:** `String`
- **Capacity Mode:** On-demand
- **Table Settings:** Default
- **Region:** Asia Pacific (Mumbai) `ap-south-1`

## Lambda Configuration

- **Function Name:** `insert-dynomodb`
- **Runtime:** Python 3.14
- **Creation Method:** Author from scratch
- **Operation:** DynamoDB `PutItem`
- **Memory / Timeout:** 128 MB / 3 seconds (default)

## Lambda Code

```python
import json
import boto3
import uuid

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('users')

def lambda_handler(event, context):

    # Generate unique user ID
    user_id = str(uuid.uuid4())

    # Get data from event
    name = event.get('name')
    email = event.get('email')

    # Insert into DynamoDB
    table.put_item(
        Item={
            'user_id': user_id,
            'name': name,
            'email': email
        }
    )

    return {
        'statusCode': 200,
        'body': json.dumps({
            'message': 'User created successfully',
            'user_id': user_id
        })
    }
```

## Test Event

```json
{
  "name": "deveopsintern",
  "email": "deveopsintern@example.com"
}
```

Expected response:

```json
{
  "statusCode": 200,
  "body": "{\"message\": \"User created successfully\", \"user_id\": \"<generated-uuid>\"}"
}
```

## IAM Permissions

The Lambda execution role is configured with an inline IAM policy containing:

- **Action:** `dynamodb:PutItem`
- **Resource:** Specific `users` DynamoDB table ARN

Example policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "dynamodb:PutItem",
      "Resource": "arn:aws:dynamodb:ap-south-1:<ACCOUNT_ID>:table/users"
    }
  ]
}
```

This follows the principle of least privilege by providing only the required access to the required DynamoDB resource.

> **Note:** Before the permission was added, the first test failed with `AccessDeniedException` because the Lambda execution role was not authorized to perform `dynamodb:PutItem` on the `users` table.

## Project Workflow

1. Created the `users` DynamoDB table.
2. Created the `insert-dynomodb` Lambda function.
3. Configured the Python Lambda code.
4. Configured the Lambda execution role.
5. Added DynamoDB `PutItem` permission.
6. Restricted the permission to the specific table ARN.
7. Created a Lambda test event with user data.
8. Invoked the Lambda function using **Test**.
9. Verified the inserted data in the DynamoDB table (**Explore items**).

## Key Features

- Serverless architecture
- DynamoDB data storage
- Python-based Lambda function
- IAM least-privilege access
- Table-level resource restriction
- Secure and scalable data insertion

## Conclusion

This project demonstrates secure and serverless data insertion using AWS Lambda and DynamoDB, with IAM least-privilege permissions for controlled table access.

## Author

**Sakshi Somvanshi**
