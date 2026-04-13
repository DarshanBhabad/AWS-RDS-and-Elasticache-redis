# AWS RDS + Redis Side-Cache Implementation

This project demonstrates the implementation of a **Side-Cache (Lazy Loading) pattern** using **Amazon RDS (MySQL/PostgreSQL)** and **Amazon ElastiCache (Redis)** to improve performance of a high-traffic e-commerce application.

---

## 👤 Author Details

- **Name:** Darshan Ganesh Bhabad  
- **PRN:** 202301040169  
- **Subject:** Cloud Native Applications  
- **Practical No:** 3  

---

## 📌 Problem Statement

In a high-traffic e-commerce platform, the **Product Catalog** is stored in Amazon RDS.  

During peak hours:
- Database CPU usage spikes  
- Every request triggers heavy SQL queries  
- Response time increases to **hundreds of milliseconds**

---

## 🎯 Objective

Implement a **Side-Cache pattern using Redis** to:
- Reduce load on RDS  
- Improve response time  
- Achieve **sub-10 ms latency for cached data**

---

## 🏗️ Architecture Overview

Client Request  
│  
▼  
Application (EC2)  
│  
├── Check Redis Cache  
│   ├── Cache Hit → Return Fast Response ⚡  
│   └── Cache Miss  
│        ▼  
│     Amazon RDS (Fetch Data)  
│        ▼  
│     Store in Redis (TTL)  
│        ▼  
│     Return Response  

---

### 🔄 Flow Summary

Client Request | Application (EC2) | Check Redis Cache | Cache Hit → Fast Response ⚡ | Cache Miss → Amazon RDS | Store in Redis (TTL) | Return Response


## ☁️ AWS Services Used

- **Amazon EC2** → Application hosting  
- **Amazon RDS (MySQL/PostgreSQL)** → Product database  
- **Amazon ElastiCache (Redis)** → In-memory caching  
- **VPC** → Network isolation  
- **NAT Gateway** → Internet access for private subnets  
- **Security Groups** → Access control  

---

## 🧠 Caching Strategy (Lazy Loading)

### Workflow:
1. Check Redis cache  
2. If data exists → return immediately (**Cache Hit**)  
3. If not → query RDS (**Cache Miss**)  
4. Store result in Redis with TTL  
5. Return response  

---

## ⚙️ Application Implementation

### Key Features:
- Redis caching using `redis-py`
- MySQL access using `pymysql`
- JSON serialization for cache storage
- TTL-based cache expiration
