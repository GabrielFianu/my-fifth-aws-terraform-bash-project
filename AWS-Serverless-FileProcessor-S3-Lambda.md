# AWS Serverless File Processor using S3 + Lambda (Free Tier, Terraform-Based)

## Introduction

This project will provision:

a. An S3 bucket where users can upload .txt files
b. A Lambda function triggered on upload
c. The Lambda reads the file, capitalizes all letters, and writes the result to another S3 bucket
d. All infrastructure is deployed via Terraform
c. The Lambda code is written in Python

**Free-tier eligible and fits AWS Solutions Architect, Terraform, and Security Specialty roles**

### 1. Creating Terraform configuration files

**Note** create directory and change to that directory.
``` mkdir name of directory
    cd name of directory
```

a. Create **provider.tf** file and the following below: 

```
provider "aws" {
  region = "us-east-1"
}
```

<img width="724" height="193" alt="Image" src="https://github.com/user-attachments/assets/1d45abfc-d281-4fa4-87bf-a71daa7aa894" />


b. Create **main.tf** file and the following below: 

```
resource "aws_s3_bucket" "input" {
  bucket = "${var.project}-input"
}

resource "aws_s3_bucket" "output" {
  bucket = "${var.project}-output"
}

resource "aws_iam_role" "lambda_exec" {
  name = "${var.project}-lambda-role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17",
    Statement = [{
      Action = "sts:AssumeRole",
      Effect = "Allow",
      Principal = {
        Service = "lambda.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "lambda_basic" {
  role       = aws_iam_role.lambda_exec.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole"
}

resource "aws_iam_role_policy_attachment" "s3_access" {
  role       = aws_iam_role.lambda_exec.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonS3FullAccess"
}

data "archive_file" "lambda_zip" {
  type        = "zip"
  source_file = "${path.module}/lambda/processor.py"
  output_path = "${path.module}/lambda/processor.zip"
}

resource "aws_lambda_function" "file_processor" {
  function_name = "${var.project}-lambda"
  handler       = "processor.lambda_handler"
  runtime       = "python3.9"
  role          = aws_iam_role.lambda_exec.arn
  filename      = data.archive_file.lambda_zip.output_path
  source_code_hash = filebase64sha256(data.archive_file.lambda_zip.output_path)
  depends_on    = [aws_iam_role_policy_attachment.lambda_basic]
}

resource "aws_s3_bucket_notification" "notify_lambda" {
  bucket = aws_s3_bucket.input.id

  lambda_function {
    lambda_function_arn = aws_lambda_function.file_processor.arn
    events              = ["s3:ObjectCreated:*"]
  }

  depends_on = [aws_lambda_permission.allow_s3]
}

resource "aws_lambda_permission" "allow_s3" {
  statement_id  = "AllowS3Invoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.file_processor.function_name
  principal     = "s3.amazonaws.com"
  source_arn    = aws_s3_bucket.input.arn
}

```

<img width="726" height="495" alt="Image" src="https://github.com/user-attachments/assets/69920c97-555e-4bcc-98f9-95671b3fbe6e" />


c. Create and configure variables.tf file

```
variable "project" {
  default = "serverless-file-processor"
}
```

<img width="730" height="132" alt="Image" src="https://github.com/user-attachments/assets/15cf0314-d4f2-439a-a172-59bb8a1f09b0" />>

d. Create and Configure Outputs.tf file

```
output "input_bucket" {
  value = aws_s3_bucket.input.bucket
}

output "output_bucket" {
  value = aws_s3_bucket.output.bucket
}

output "lambda_function_name" {
  value = aws_lambda_function.file_processor.function_name
}
```

<img width="651" height="318" alt="Image" src="https://github.com/user-attachments/assets/afdd4836-89ff-49aa-a318-d84d39a7c7b1" />


e. lambda/processor.py
python

import boto3
import os

s3 = boto3.client('s3')

def lambda_handler(event, context):
    source_bucket = event['Records'][0]['s3']['bucket']['name']
    key = event['Records'][0]['s3']['object']['key']
    dest_bucket = source_bucket.replace("input", "output")

    response = s3.get_object(Bucket=source_bucket, Key=key)
    content = response['Body'].read().decode('utf-8')
    capitalized = content.upper()

    s3.put_object(
        Bucket=dest_bucket,
        Key=f"CAPITALIZED_{key}",
        Body=capitalized.encode('utf-8')
    )

    return {
        'statusCode': 200,
        'body': 'File processed successfully'
    }

<img width="704" height="466" alt="Image" src="https://github.com/user-attachments/assets/14e71df9-4d2e-4ca3-83f5-cfee328794ab" />

### 2. Initialize Terraform
Run

```
terraform init
```

<img width="624" height="648" alt="Image" src="https://github.com/user-attachments/assets/a88e1415-09ea-460f-87b2-a4e328c10750" />

---

### 3. Validate & Plan

Run

```
terraform validate
```

<img width="563" height="103" alt="Image" src="https://github.com/user-attachments/assets/a12c0a42-7861-4c44-8e78-b6751f46e21a" />

Run

```
terraform plan
```

<img width="625" height="603" alt="Image" src="https://github.com/user-attachments/assets/548f2e97-0e92-489f-a7db-d247451278d8" />


---

### 4. Deploy Resources


```
terraform apply
```
Type and enter **yes** when prompted.


<img width="627" height="505" alt="Image" src="https://github.com/user-attachments/assets/a71e4424-4cb7-475a-b9a3-8d0c76d9e5e0" />

---

### 5. Visit the Public IP
Terraform will print something like:

Outputs:
public_ip = "IP address"

**Test It**
After running terraform apply, copy the output public IP and open it in your browser. You should see the Nginx welcome page.

---

###. 6. Confirm resources provisioned on terraform

Run

```
terraform state list
```
and
```
terraform show
```

<img width="1089" height="209" alt="Image" src="https://github.com/user-attachments/assets/7d14b95a-ab76-434b-bba7-632b740c6809" />


---

### 7. Cleanup (Avoid Charges)
a. To destroy all provisioned infrastructure:


Run
```
terraform destroy
```

b. Run the following to confirm
bash
```
terraform state list
```
and
```
terraform show
```




---

###. 6. Confirm resources provisioned and destroyed from the Console


<img width="605" height="205" alt="Image" src="https://github.com/user-attachments/assets/e972ab01-4d5c-42ee-b5c7-9930a25ca382" />


![Image](https://github.com/user-attachments/assets/010f5eaf-0878-4202-8961-43ade56f5905)


![Image](https://github.com/user-attachments/assets/eb18bd04-0f3c-43ad-b20c-e4ea72a7dc34)


![Image](https://github.com/user-attachments/assets/5b4f710a-e6a8-426a-a464-e2bd73eee0b7)


![Image](https://github.com/user-attachments/assets/f562b5af-b6ec-4d2f-800f-ab8ed44209ec)


![Image](https://github.com/user-attachments/assets/70d8682c-cc10-430f-8386-33e3edab7df2)


![Image](https://github.com/user-attachments/assets/c5ed4605-8965-421d-84df-2391d7ba5e88)


![Image](https://github.com/user-attachments/assets/8fa96a33-9a63-4fd9-a215-314eb866ab61)


![Image](https://github.com/user-attachments/assets/6239eb8e-ad64-4f5b-b055-200061f983cf)


![Image](https://github.com/user-attachments/assets/d3f146ca-c742-4d18-8861-0bd128d432f4)


![Image](https://github.com/user-attachments/assets/d6725011-3b60-4892-a985-d52433cfd044)

<img width="387" height="181" alt="Image" src="https://github.com/user-attachments/assets/f8f016ba-1a62-49c2-beb9-28fa44b43edc" />
