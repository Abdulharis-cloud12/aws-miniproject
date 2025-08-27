# 🚀 Deploying a Node.js Application with AWS EC2 and RDS using Docker

## 👋 Overview
This project demonstrates deploying a **Node.js application** on **AWS EC2** using **Docker**, and integrating it with **AWS RDS** for persistent SQL database storage.
> ⚠️ Note: The Node.js application used in this project is a **public Docker image** available on DockerHub. My focus was on deploying it in AWS infrastructure, connecting it to RDS, and validating database operations.

---
## 🏗 Architecture
```
User → EC2 (Docker Container) → RDS (SQL Database)
```

---
## 🛠 Steps Followed
1. Created an EC2 instance and configured the required security groups.
2. Installed Docker on EC2 and pulled the public Node.js Docker image.
3. Set up RDS instance and configured database credentials.
4. Connected the Node.js container running on EC2 to the RDS instance.
5. Ran SQL queries from the EC2 instance to verify data storage and retrieval.
6. Documented results and workflow for the report.

---
## 💡 Skills Learned / Tools Used
- AWS EC2 – setting up instances and security groups
- AWS RDS – database setup and connectivity
- Docker – pulling and running containerized applications
- SQL – executing queries and validating data
- Cloud Networking – connecting EC2 instances to RDS

---
## ✅ Conclusion
This mini-project strengthened my understanding of **cloud deployment, containerization, and database integration**, demonstrating an end-to-end workflow in AWS.

---
## 📝 Author
**Abdulharis Shaikh**
Aspiring DevOps Engineer | CLoud Enthusiast

---
## 📜 License
This project focuses on deployment and learning; the original Node.js application is publicly available via DockerHub.
