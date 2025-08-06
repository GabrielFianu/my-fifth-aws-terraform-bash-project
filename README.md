# AWS Serverless File Processor with S3 and Lambda

This project provisions a secure, serverless architecture on AWS using Terraform and Python. It uses S3 buckets and a Lambda function to process uploaded text files. When a user uploads a `.txt` file, the Lambda function capitalizes its contents and writes it to a backup bucket.

## Architecture

1. Upload `.txt` to `input-bucket`
2. S3 triggers Lambda
3. Lambda processes and saves capitalized file to `output-bucket`

## Tech Used

- AWS S3
- AWS Lambda (Python)
- Terraform (IaC)
- IAM Roles & Permissions

## Structure

├── main.tf
├── provider.tf
├── variables.tf
├── outputs.tf
├── lambda/
│ └── processor.py
├── iam.tf
└── README.md
