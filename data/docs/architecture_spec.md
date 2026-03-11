# System Architecture Specification

## Overview

This document defines the technical architecture for our cloud-native application platform. The system is designed to handle **10,000 requests per minute** with high availability and fault tolerance.

## Architecture Pattern

**Type**: Microservices Architecture  
**Communication**: REST APIs + gRPC for inter-service communication  
**Deployment**: Kubernetes on AWS EKS  
**Performance Target**: 10,000 requests/minute (167 requests/second)

## Core Microservices

### 1. Auth Service

**Purpose**: Handle all authentication and authorization operations  
**Port**: 8001  
**Technology**: Node.js + Express + Auth0 SDK  
**Database**: MongoDB (users, sessions collections)

#### Responsibilities
- User registration and login
- JWT token generation and validation
- Session management
- Password reset and email verification
- OAuth integration (Google, GitHub)
- Multi-factor authentication (MFA)

#### API Endpoints
```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
POST   /api/auth/refresh
GET    /api/auth/verify
POST   /api/auth/reset-password
```

#### Environment Variables
```bash
AUTH_SERVICE_PORT=8001
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/auth_db
AUTH0_DOMAIN=your-tenant.auth0.com
AUTH0_CLIENT_ID=<client-id>
AUTH0_CLIENT_SECRET=<client-secret>
JWT_SECRET=<secret-key>
JWT_EXPIRATION=3600
REDIS_URL=redis://localhost:6379
```

#### Performance Metrics
- Response time: < 100ms (p95)
- Throughput: 2,000 requests/minute
- Availability: 99.9% uptime

#### Scaling Strategy
- Horizontal scaling: 3-10 pods based on CPU usage
- Auto-scaling threshold: 70% CPU utilization
- Connection pooling: 50 connections per instance

### 2. Data Service

**Purpose**: Manage all business data and CRUD operations  
**Port**: 8002  
**Technology**: Python + FastAPI  
**Database**: MongoDB (projects, tasks, files collections)

#### Responsibilities
- Project management (create, read, update, delete)
- Task tracking and assignment
- File upload and storage (AWS S3)
- Data validation and sanitization
- Audit logging
- Data export (CSV, JSON, Excel)

#### API Endpoints
```
GET    /api/data/projects
POST   /api/data/projects
GET    /api/data/projects/:id
PUT    /api/data/projects/:id
DELETE /api/data/projects/:id
GET    /api/data/tasks
POST   /api/data/tasks
PUT    /api/data/tasks/:id
```

#### Environment Variables
```bash
DATA_SERVICE_PORT=8002
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/data_db
DB_URL=mongodb+srv://user:pass@cluster.mongodb.net/data_db
AWS_S3_BUCKET=app-data-prod
AWS_ACCESS_KEY_ID=<access-key>
AWS_SECRET_ACCESS_KEY=<secret-key>
AWS_REGION=us-east-1
MAX_FILE_SIZE=52428800
REDIS_CACHE_TTL=300
```

#### Performance Metrics
- Response time: < 200ms (p95)
- Throughput: 5,000 requests/minute
- Database query time: < 50ms (p95)

#### Caching Strategy
- Redis for frequently accessed data
- Cache invalidation on data updates
- TTL: 5 minutes for list queries, 15 minutes for single items

#### Data Validation
```python
from pydantic import BaseModel, Field

class ProjectCreate(BaseModel):
    name: str = Field(..., min_length=3, max_length=100)
    description: str = Field(..., max_length=500)
    owner_id: str
    tags: list[str] = []
```

### 3. Search Service

**Purpose**: Provide fast full-text search across all data  
**Port**: 8003  
**Technology**: Python + FastAPI + Pinecone  
**Vector Database**: Pinecone  
**Embeddings**: Cohere

#### Responsibilities
- Index documents and data for search
- Semantic search using vector embeddings
- Keyword-based search
- Search result ranking and filtering
- Real-time index updates
- Search analytics and logging

#### API Endpoints
```
POST   /api/search/index
POST   /api/search/query
GET    /api/search/suggestions
DELETE /api/search/index/:id
GET    /api/search/stats
```

#### Environment Variables
```bash
SEARCH_SERVICE_PORT=8003
PINECONE_API_KEY=<api-key>
PINECONE_ENVIRONMENT=us-east-1-aws
PINECONE_INDEX_NAME=app-search
COHERE_API_KEY=<api-key>
COHERE_MODEL=embed-multilingual-v3.0
EMBEDDING_DIMENSION=1024
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/search_db
REDIS_URL=redis://localhost:6379
MAX_SEARCH_RESULTS=50
```

#### Search Implementation
```python
from pinecone import Pinecone
from cohere import Client

# Initialize clients
pc = Pinecone(api_key=os.environ["PINECONE_API_KEY"])
index = pc.Index("app-search")
cohere_client = Client(api_key=os.environ["COHERE_API_KEY"])

# Search function
async def semantic_search(query: str, top_k: int = 10):
    # Generate embedding
    embedding = cohere_client.embed(
        texts=[query],
        model="embed-multilingual-v3.0"
    ).embeddings[0]
    
    # Query Pinecone
    results = index.query(
        vector=embedding,
        top_k=top_k,
        include_metadata=True
    )
    
    return results
```

#### Performance Metrics
- Search latency: < 150ms (p95)
- Throughput: 3,000 requests/minute
- Index update time: < 500ms per document

#### Indexing Strategy
- Real-time indexing via message queue
- Batch indexing for bulk operations
- Incremental updates to minimize downtime

## Infrastructure Components

### API Gateway

**Technology**: Kong API Gateway  
**Purpose**: Single entry point for all client requests

#### Features
- Request routing to microservices
- Rate limiting: 100 requests/minute per user
- Authentication validation
- Request/response logging
- CORS handling
- SSL termination

#### Configuration
```yaml
services:
  - name: auth-service
    url: http://auth-service:8001
    routes:
      - paths: [/api/auth]
  - name: data-service
    url: http://data-service:8002
    routes:
      - paths: [/api/data]
  - name: search-service
    url: http://search-service:8003
    routes:
      - paths: [/api/search]
```

### Message Queue

**Technology**: RabbitMQ  
**Purpose**: Asynchronous communication between services

#### Queues
- `search-indexing` - Document indexing tasks
- `email-notifications` - Email sending queue
- `audit-logs` - Audit event processing
- `data-sync` - Cross-service data synchronization

### Caching Layer

**Technology**: Redis Cluster  
**Configuration**: 3 master nodes, 3 replica nodes

#### Use Cases
- API response caching
- Session storage
- Rate limiting counters
- Search result caching
- Temporary data storage

### Load Balancer

**Technology**: AWS Application Load Balancer (ALB)  
**Algorithm**: Round-robin with health checks

#### Health Check Configuration
```
Interval: 30 seconds
Timeout: 5 seconds
Healthy threshold: 2
Unhealthy threshold: 3
```

## Environment Variables Summary

### Global Variables
```bash
# Database
DB_URL=mongodb+srv://user:pass@cluster.mongodb.net/main_db
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/main_db

# Search & AI
COHERE_API_KEY=<cohere-api-key>
PINECONE_API_KEY=<pinecone-api-key>

# Authentication
AUTH0_DOMAIN=your-tenant.auth0.com
AUTH0_CLIENT_ID=<client-id>
AUTH0_CLIENT_SECRET=<client-secret>
JWT_SECRET=<jwt-secret>

# AWS
AWS_ACCESS_KEY_ID=<access-key>
AWS_SECRET_ACCESS_KEY=<secret-key>
AWS_REGION=us-east-1
AWS_S3_BUCKET=app-storage-prod

# Redis
REDIS_URL=redis://redis-cluster:6379

# RabbitMQ
RABBITMQ_URL=amqp://user:pass@rabbitmq:5672

# Application
NODE_ENV=production
LOG_LEVEL=info
API_VERSION=v1
```

## Performance Requirements

### System-Wide Targets
- **Throughput**: 10,000 requests per minute (167 req/sec)
- **Latency**: p95 < 300ms, p99 < 500ms
- **Availability**: 99.9% uptime (43 minutes downtime/month)
- **Error Rate**: < 0.1%

### Load Distribution
- Auth Service: 20% (2,000 req/min)
- Data Service: 50% (5,000 req/min)
- Search Service: 30% (3,000 req/min)

### Scaling Strategy
```yaml
# Kubernetes HPA configuration
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: data-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: data-service
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

## Security

### Authentication & Authorization
- JWT tokens with 1-hour expiration
- Refresh tokens with 7-day expiration
- Role-based access control (RBAC)
- API key authentication for service-to-service

### Data Protection
- Encryption at rest (AES-256)
- TLS 1.3 for all communications
- Secrets management via AWS Secrets Manager
- Regular security audits

### Network Security
- Private VPC for service communication
- Security groups and NACLs
- WAF rules for DDoS protection
- Rate limiting at API Gateway

## Monitoring & Observability

### Metrics Collection
- **Tool**: Prometheus + Grafana
- **Metrics**: Request rate, latency, error rate, CPU, memory

### Logging
- **Tool**: ELK Stack (Elasticsearch, Logstash, Kibana)
- **Log Level**: INFO in production, DEBUG in staging

### Distributed Tracing
- **Tool**: Jaeger
- **Sampling**: 10% of requests

### Alerting
- **Tool**: PagerDuty
- **Alerts**: High error rate, slow response time, service down

## Disaster Recovery

### Backup Strategy
- MongoDB: Automated daily snapshots, 30-day retention
- Redis: AOF persistence with fsync every second
- S3: Versioning enabled, cross-region replication

### High Availability
- Multi-AZ deployment across 3 availability zones
- Auto-scaling for all services
- Database replica sets with automatic failover
- RTO: 15 minutes, RPO: 5 minutes
