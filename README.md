# Design-Pastebin.com -High-Level Design

This repository contains my High-Level Design (HLD) for a Pastebin.com(Bit.il) like application.
# HLD Diagram
The diagram below shows the architecture and components from my original design.
![alt text](image-2.png)

Components
- DNS
- CDN
- Load Balancer – ELB / HAProxy
- Web Servers
- Write API
- Read API
- NoSQL Database – Primary and replica
- Cache – With replication
- Object Storage
- Amazon S3
- EC2, Docker, ECR and Kubernetes
Basic Flow
- Write: User → Load Balancer → Web Server → Write API → Database
- Read: User → Load Balancer → Web Server → Read API → Cache / Database