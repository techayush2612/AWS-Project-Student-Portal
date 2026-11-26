# AWS-Project-Student-Portal
A working interactive portal demo is accessible through an AWS-hosted web server.
AWS Cloud-Based Student Portal

Project Overview

The AWS Cloud-Based Student Portal is an interactive, browser-based web application hosted on Amazon Web Services (AWS).

The project demonstrates how cloud services can be used to deploy and access a web application through an EC2 public IPv4 address.

The portal provides different sections such as Dashboard, My Profile, My Courses, Attendance, Assignments, Results, and Notices.

Project Objectives

- Deploy a web application on AWS Cloud.
- Understand cloud computing and server hosting.
- Configure AWS networking and storage services.
- Manage cloud access permissions using IAM.
- Create an interactive student portal interface.

Features

- Interactive dashboard
- Student profile section
- Course information
- Attendance overview
- Assignment status
- Results and notices section
- Navigation between sections without reloading the page

AWS Services Used

AWS Service| Purpose
Amazon EC2| Hosts the Linux server and website
Amazon S3| Stores the uploaded project file
AWS IAM| Manages access permissions
Amazon EBS| Provides persistent block storage for EC2
Amazon VPC| Provides networking, subnet, and internet routing

Technology Stack

- HTML
- CSS
- JavaScript
- Amazon Linux / Linux
- Apache Web Server
- Amazon Web Services (AWS)

Architecture

The application follows a simple cloud hosting architecture:

User Browser → Amazon VPC → Amazon EC2 → Student Portal

Supporting AWS services:

- Amazon EBS for persistent storage
- Amazon S3 for project file storage
- AWS IAM Role for secure S3 read access

Deployment Workflow

1. Create an S3 bucket and upload the project file.
2. Create an IAM role with S3 read-only permissions.
3. Configure the VPC, subnet, and internet gateway route.
4. Launch an EC2 Linux instance.
5. Install and configure the Apache web server.
6. Upload the website files to the server.
7. Open the EC2 public IPv4 address in a web browser.

Live Demo

The project was deployed on an Amazon EC2 instance.

Demo URL: http://44.202.198.233

Note: The website is accessible only while the EC2 instance is running and the public IP address remains valid.

Project Limitations

- The portal uses static demonstration data.
- No real student authentication is implemented.
- No live student database is connected.
- Student records cannot be updated dynamically.

Future Enhancements

- Implement secure student login.
- Add role-based access control.
- Connect a database for student records.
- Enable HTTPS with a custom domain.
- Add monitoring and auto-scaling capabilities.

Team Members

- Nikhil Kushwaha
- Ayush Kumar
- Uday Pratap Singh

Institution

Shri Ramswaroop Memorial University
B.Tech CSE | Data Science & AI

---

Project Type: AWS Cloud Computing Capstone
Status: Deployed Interactive Demo
