# AWS Elastic Beanstalk Blue-Green Deployment

## 🚀 Project Overview
This project demonstrates a **Blue-Green Deployment** strategy using **AWS Elastic Beanstalk**.

- **Blue Environment** → Java Application (single instance)
- **Green Environment** → Python Sample Application (single instance)
- Traffic is swapped from Blue → Green using **CNAME Swap** to achieve zero downtime.

## 🛠️ AWS Services & Roles
- **Elastic Beanstalk Service Role** → manages AWS resources (Auto Scaling, ELB, CloudWatch).
- **EC2 Instance Profile Role** → allows EC2 instances to fetch app versions, write logs, etc.

## 📑 Full Project Report (PDF)
👉 [Click here to view/download the PDF][(https://drive.google.com/your-public-share-link)](https://drive.google.com/file/d/1jxR1ZwqL7E0rNBT152yA5rQKSJOanrXF/view?usp=sharing)

## 🔧 Deployment Steps (Summary)
1. Deploy **Blue environment** with a Java app.  
2. Create a **Green environment** with Python sample app.  
3. Verify Green environment health & test functionality.  
4. Swap CNAMEs → Production traffic now points to Green.  
5. Monitor and then decommission Blue environment.  



# Swap traffic (usually done from Console)
# eb swap myapp-blue --destination myapp-green
