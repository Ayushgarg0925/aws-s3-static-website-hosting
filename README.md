# AWS S3 Static Website Hosting 🚀

## 📌 Project Overview

This project demonstrates how to host a static website on Amazon S3 using Static Website Hosting. The website files were uploaded to an S3 bucket and made publicly accessible through a bucket policy.

The objective of this project was to gain hands-on experience with AWS S3, bucket permissions, and static website deployment.

---

## 🏗️ Architecture

```text
User Browser
      │
      ▼
Amazon S3 Bucket
      │
      ▼
Static Website Hosting
      │
      ▼
Hosted Static Website
```

---

## ☁️ AWS Services Used

* Amazon S3
* Static Website Hosting
* Bucket Policy
* IAM

---

## 🎯 Project Objectives

* Create and configure an Amazon S3 bucket
* Upload website files and assets
* Enable Static Website Hosting
* Configure public access using Bucket Policy
* Deploy and access the website through an S3 endpoint

---

## 📂 Project Structure

```text
aws-s3-static-website-hosting/
│
├── index.html
├── screenshots/
│   ├── bucket-created.png
│   ├── files-uploaded.png
│   ├── static-hosting-enabled.png
│   ├── bucket-policy.png
│   └── website-running.png
└── README.md
```

---

## 🛠️ Implementation Steps

### Step 1: Create S3 Bucket

* Created a unique Amazon S3 bucket
* Selected AWS region
* Disabled Block Public Access settings

### Step 2: Upload Website Files

* Uploaded website files and assets
* Verified all files were successfully uploaded

### Step 3: Enable Static Website Hosting

* Enabled Static Website Hosting
* Configured `index.html` as the index document

### Step 4: Configure Bucket Policy

* Added a bucket policy to allow public access
* Granted `s3:GetObject` permission

### Step 5: Access Website

* Obtained the S3 Website Endpoint
* Verified website accessibility through a browser

---

## 🔒 Bucket Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowPublicReadAccess",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

---

## 🚀 Project Outcome

Successfully deployed a static website using Amazon S3 without using a traditional web server such as Apache or Nginx.

The website is publicly accessible through the AWS S3 Website Endpoint.

---

## 📚 Key Learnings

* Amazon S3 Fundamentals
* Static Website Hosting
* Bucket Policies
* Public Access Management
* AWS Console Navigation
* Cloud-Based Website Deployment

---

## 👨‍💻 Author

**Ayush Garg**

AWS Cloud & DevOps Enthusiast

GitHub: https://github.com/Ayushgarg0925

LinkedIn: https://www.linkedin.com/in/your-linkedin-profile
