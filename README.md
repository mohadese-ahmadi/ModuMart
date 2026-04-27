ModuMart is a modular marketplace platform built with Microservices architecture.
What does ModuMart actually do?
A marketplace with microservices architecture:

## 1. Authentication Service (User Management)
Registration, Login, Authentication with JWT, Refresh Token
Roles: Admin, Seller, Customer

## 2. Product Service (Product Management)
Product Creation by Seller, Inventory Management, Price, Category, Images, Search (with Redis Cache)

## 3. Order Service (Shopping Cart + Order)
Add to Cart, Place Order, Apply Discount, Calculate Final Amount, Manage Order Status

## 4. Message Broker (RabbitMQ or Kafka)
To send important events: New Product Created, Order Placed, Inventory Changed, Payment Made

## 5. API Gateway
All requests from one input, Connect services, JWT management, Rate limiting

## 6. Dockerization + Deployment
Each service has its own Dockerfile, docker-compose for local
Later we can add Docker Swarm or Kubernetes

## 7. Logging + Monitoring
ELK Stack (Elasticsearch + Logstash + Kibana) or Prometheus + Grafana