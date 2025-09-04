# AWS-Translate-Automation-with-S3-and-Lambda
This project explored the idea of how we can translate from one targeted language to another.

# AWS IaC Translation Project

This project demonstrates how to **design, develop, and implement an Infrastructure-as-Code (IaC) solution on AWS** for automated language translation using **AWS Translate**, **Amazon S3**, **Terraform/CloudFormation**, and **Python (Boto3)**.  

The solution allows you to upload a JSON file containing text and language metadata into an **input S3 bucket**. The file is then processed by an **AWS Lambda function** that translates the text into the target language and stores the translated JSON in an **output S3 bucket**.

---

## 🚀 Project Objectives
- Research and integrate AWS Translate and Amazon S3.  
- Provision two S3 buckets:  
  - `request-bucket` → for input files.  
  - `response-bucket` → for translated output files.  
- Implement IAM policies for secure access.  
- Write Infrastructure-as-Code (Terraform/CloudFormation).  
- Develop a **Python script (Boto3)** to handle translation.  
- Automate translation using **AWS Lambda** + S3 triggers.  
- Keep everything within AWS Free Tier usage limits.  

---

## 🏗️ System Architecture

<img width="1536" height="1024" alt="Automated Translation System Architecture" src="https://github.com/user-attachments/assets/d7249ef8-26cb-4dd2-a06b-42c4b7fe1424" />



## ⚙️ Phase 1: Infrastructure Setup with Terraform

I use **Terraform** to provision AWS resources:  

- **S3 buckets** → one for input requests, one for translated outputs.  
- **IAM role & policy** → grants Lambda access to S3 + Translate.  

---

### 📂 Terraform Code

```hcl
provider "aws" {
  region = "us-east-1"
}

# Input Bucket (for translation requests)
resource "aws_s3_bucket" "request_bucket" {
  bucket        = "request-bucket-translate-demo"
  force_destroy = true
}

# Output Bucket (for translated responses)
resource "aws_s3_bucket" "response_bucket" {
  bucket        = "response-bucket-translate-demo"
  force_destroy = true
}

# IAM Role for Lambda
resource "aws_iam_role" "lambda_role" {
  name = "lambda_translate_role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17",
    Statement = [{
      Effect = "Allow",
      Principal = { Service = "lambda.amazonaws.com" },
      Action = "sts:AssumeRole"
    }]
  })
}

# IAM Policy for Lambda (S3 + Translate + Logs)
resource "aws_iam_policy" "lambda_policy" {
  name = "lambda_translate_policy"
  policy = jsonencode({
    Version = "2012-10-17",
    Statement = [
      {
        Effect   = "Allow",
        Action   = [
          "translate:*",
          "s3:*",
          "logs:*"
        ],
        Resource = "*"
      }
    ]
  })
}

# Attach Policy to Role
resource "aws_iam_role_policy_attachment" "lambda_policy_attach" {
  role       = aws_iam_role.lambda_role.name
  policy_arn = aws_iam_policy.lambda_policy.arn
}

---

### 💻 Phase 2: Python Translation Script (Boto3 + AWS Lambda)

This Python script is deployed as an **AWS Lambda function**.  
It will:  
- Read an uploaded JSON file from the **request bucket**.  
- Extract source language, target language, and text.  
- Use **AWS Translate** to perform the translation.  
- Save the result as a new JSON file.  
- Upload the translated file to the **response bucket**.  


```

### 📂  Python Code (`lambda_function.py`)


```python
import boto3
import json
import os

# Initialize AWS clients
s3 = boto3.client("s3")
translate = boto3.client("translate")

def lambda_handler(event, context):
    try:
        # Extract bucket and object info from event
        bucket = event["Records"][0]["s3"]["bucket"]["name"]
        key = event["Records"][0]["s3"]["object"]["key"]

        # Download the input file to /tmp (Lambda’s local storage)
        local_path = f"/tmp/{os.path.basename(key)}"
        s3.download_file(bucket, key, local_path)

        # Load JSON file content
        with open(local_path, "r") as f:
            data = json.load(f)

        source_lang = data.get("SourceLanguageCode", "en")
        target_lang = data.get("TargetLanguageCode", "es")
        text_to_translate = data.get("Text", "")

        # Call AWS Translate
        response = translate.translate_text(
            Text=text_to_translate,
            SourceLanguageCode=source_lang,
            TargetLanguageCode=target_lang
        )

        # Prepare translated output JSON
        output_data = {
            "SourceLanguageCode": source_lang,
            "TargetLanguageCode": target_lang,
            "OriginalText": text_to_translate,
            "TranslatedText": response["TranslatedText"]
        }

        # Save translated file
        output_file = f"/tmp/translated_{os.path.basename(key)}"
        with open(output_file, "w") as f:
            json.dump(output_data, f)

        # Upload to response bucket
        response_bucket = "response-bucket-translate-demo"
        s3.upload_file(output_file, response_bucket, f"translated_{key}")

        return {"status": "success", "file": f"translated_{key}"}

    except Exception as e:
        print(f"Error processing file {key}: {e}")
        raise e

```

## 📦 Packaging the Lambda Function (PowerShell)

When working on **Windows/PowerShell**, you can zip and prepare your Lambda function as follows:

### 1. Navigate to the folder containing your `lambda_function.py`
```powershell
cd "C:\path\to\your\lambda\code"
Compress-Archive -Path lambda_function.py -DestinationPath function.zip -Force
```
to zip the lambda function

```
```

## 🚀 Deploying Infrastructure with Terraform

Use the following commands to set up your AWS infrastructure:

```bash
# Initialize Terraform (downloads providers and sets up state)
terraform init

# Preview the resources Terraform will create
terraform plan

# Apply the configuration to create AWS resources
terraform apply -auto-approve

```
<img width="1920" height="1080" alt="buckets" src="https://github.com/user-attachments/assets/0b9c054d-49b0-4362-aa2b-a90863b39355" />
<img width="1920" height="1080" alt="lamba fuction" src="https://github.com/user-attachments/assets/9c783810-50e7-4d44-a5f2-eba137ee0b39" />

```


```
### 📌 Translation Workflow

### 📨 Upload the Request File
- Upload `request.json` into the **request bucket** (`request-bucket-translate-demo`).  
- This upload will **trigger the Lambda function automatically**.

### ⚙️ Translation Process
- The **Lambda function** reads the request file.  
- It sends the `text` to **AWS Translate**.  
- The translated output is generated.

### 📤 Check the Response
- A new file (e.g., `response.json`) will be saved in the **response bucket** (`response-bucket-translate-demo`).  
- Example response:

```json
{
  "source_language": "en",
  "target_language": "fr",
  "original_text": "Hello, welcome to our translation service!",
  "translated_text": "Bonjour, bienvenue dans notre service de traduction!"
}

```
Request in request_bucket
<img width="1920" height="1080" alt="res1" src="https://github.com/user-attachments/assets/a4d79ac3-8987-43c3-9188-952fca0508df" />

Response downlaoded from response_bucket
<img width="1920" height="1080" alt="r1" src="https://github.com/user-attachments/assets/b15bb125-3ca4-4ab8-9fc8-c312c8f24ea1" />

```


```

### 🎯 Conclusion

This project demonstrated how to build a **serverless translation pipeline** using **Terraform, AWS Lambda, Amazon S3, and AWS Translate**.  
By automating the workflow with Infrastructure-as-Code (IaC), we ensured a **scalable, cost-effective, and easy-to-manage solution** that stays within AWS Free Tier limits.

### 🌍 Real-World Usage
Many global companies rely on **AWS Translate** for multilingual communication and content delivery, including:  
- **Airbnb** → powering global customer experiences.  
- **Slack** → enabling seamless multilingual collaboration.  
- **HubSpot** → providing marketing tools in multiple languages.  
- **Skyscanner** → serving travelers in their preferred languages.  

### 💡 How This Helps
- Eliminates the need for manual translations.  
- Reduces costs by using a pay-as-you-go serverless model.  
- Makes applications accessible to users worldwide in their native languages.  
- Provides developers with a repeatable and automated way to deploy translation infrastructure.  

---

🙏 **Thank you for following through this project!**  
We hope this inspires you to explore **AWS, IaC, and serverless solutions** for your own multilingual applications.  

📧 **Contact:** [osmanabdul83@gmail.com](mailto:osmanabdul83@gmail.com)
