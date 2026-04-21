# Quatrain Core Documentation

![Quatrain Core Logo](assets/logo.png)

Welcome to the Quatrain Core documentation. Below is the directory of all available packages grouped by their ecosystem family.

## Architecture Overview

```mermaid
flowchart TD
    classDef data fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px,color:#000
    classDef queue fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#000
    classDef cloud fill:#f3e5f5,stroke:#4a148c,stroke-width:2px,color:#000
    classDef abstraction fill:#fff,stroke:#333,stroke-width:2px,stroke-dasharray: 5 5,color:#000

    subgraph Cloud ["☁️ Auth & Cloud"]
        cloudwrapper([🧩 cloudwrapper]):::abstraction
        auth([🧩 auth]):::abstraction
        cloudwrapper_fb[🔥 cloudwrapper-firebase]:::cloud
        cloudwrapper_sb[⚡ cloudwrapper-supabase]:::cloud
        auth_fb[🔥 auth-firebase]:::cloud
        auth_sb[⚡ auth-supabase]:::cloud
        
        cloudwrapper --- cloudwrapper_fb
        cloudwrapper --- cloudwrapper_sb
        cloudwrapper_fb ~~~ cloudwrapper_sb
        
        auth --- auth_fb
        auth --- auth_sb
        auth_fb ~~~ auth_sb
    end

    subgraph Messaging ["📨 Queue & Messaging"]
        queue([🧩 queue]):::abstraction
        messaging([🧩 messaging]):::abstraction
        queue_amqp[🐇 queue-amqp]:::queue
        queue_aws[☁️ queue-aws]:::queue
        queue_gcp[🌐 queue-gcp]:::queue
        messaging_fb[🔥 messaging-firebase]:::queue
        
        queue --- queue_amqp
        queue --- queue_aws
        queue --- queue_gcp
        queue_amqp ~~~ queue_aws
        queue_aws ~~~ queue_gcp
        
        messaging --- messaging_fb
    end

    subgraph Data ["🗄️ Storage & Data"]
        backend([🧩 backend]):::abstraction
        storage([🧩 storage]):::abstraction
        backend_fs[🔥 backend-firestore]:::data
        backend_pg[🐘 backend-postgres]:::data
        backend_sq[🗃️ backend-sqlite]:::data
        storage_fb[🔥 storage-firebase]:::data
        storage_s3[☁️ storage-s3]:::data
        storage_sb[⚡ storage-supabase]:::data
        
        backend --- backend_fs
        backend --- backend_pg
        backend --- backend_sq
        backend_fs ~~~ backend_pg
        backend_pg ~~~ backend_sq
        
        storage --- storage_fb
        storage --- storage_s3
        storage --- storage_sb
        storage_fb ~~~ storage_s3
        storage_s3 ~~~ storage_sb
    end

    subgraph Foundations ["🏗️ Foundations"]
        core([⚙️ core]):::abstraction
        log([⚙️ log]):::abstraction
        worker([⚙️ worker]):::abstraction
        
        core ~~~ log
        log ~~~ worker
    end

    worker -. "listens to" .-> queue
    backend -. "persists" .-> core
    cloudwrapper -. "initializes" .-> backend & storage & auth
```

## Foundations
_Base packages handling memory objects, logging, and background worker structures._

| Package | Description | Links |
|---------|-------------|-------|
| **`core`** | The foundation of the framework providing in-memory business objects. | [Overview](core-Overview) <br> [How-To](core-HowTo) |
| **`log`** | Centralized, flexible logging system with custom adapters. | [Overview](log-Overview) <br> [How-To](log-HowTo) |
| **`worker`** | Toolkit for building daemon processes and reporting progress. | [Overview](worker-Overview) <br> [How-To](worker-HowTo) |

## Storage & Data
_Tools to interact with databases and blob storage seamlessly._

| Package | Description | Links |
|---------|-------------|-------|
| **`backend`** | Persistence layer abstracting database operations. | [Overview](backend-Overview) <br> [How-To](backend-HowTo) |
| **`backend-firestore`** | Google Cloud Firestore database adapter. | [Overview](backend-firestore-Overview) <br> [How-To](backend-firestore-HowTo) |
| **`backend-postgres`** | PostgreSQL database adapter (Supabase & RDS). | [Overview](backend-postgres-Overview) <br> [How-To](backend-postgres-HowTo) |
| **`backend-sqlite`** | Local SQLite database adapter for testing. | [Overview](backend-sqlite-Overview) <br> [How-To](backend-sqlite-HowTo) |
| **`storage`** | Unified file and blob storage abstraction. | [Overview](storage-Overview) <br> [How-To](storage-HowTo) |
| **`storage-firebase`** | Firebase Cloud Storage adapter. | [Overview](storage-firebase-Overview) <br> [How-To](storage-firebase-HowTo) |
| **`storage-s3`** | AWS S3 and S3-compatible storage adapter. | [Overview](storage-s3-Overview) <br> [How-To](storage-s3-HowTo) |
| **`storage-supabase`** | Supabase Storage adapter. | [Overview](storage-supabase-Overview) <br> [How-To](storage-supabase-HowTo) |

## Queue & Messaging
_Asynchronous communication packages to dispatch jobs and notifications._

| Package | Description | Links |
|---------|-------------|-------|
| **`queue`** | Central queue and message broker abstraction. | [Overview](queue-Overview) <br> [How-To](queue-HowTo) |
| **`queue-amqp`** | AMQP 0-9-1 adapter for RabbitMQ integration. | [Overview](queue-amqp-Overview) <br> [How-To](queue-amqp-HowTo) |
| **`queue-aws`** | Amazon SQS adapter for serverless queueing. | [Overview](queue-aws-Overview) <br> [How-To](queue-aws-HowTo) |
| **`queue-gcp`** | Google Cloud Pub/Sub adapter for global messaging. | [Overview](queue-gcp-Overview) <br> [How-To](queue-gcp-HowTo) |
| **`messaging`** | Unified abstraction for sending emails, SMS, and pushes. | [Overview](messaging-Overview) <br> [How-To](messaging-HowTo) |
| **`messaging-firebase`** | Firebase Cloud Messaging adapter. | [Overview](messaging-firebase-Overview) <br> [How-To](messaging-firebase-HowTo) |

## Auth & Cloud
_Authentication and wrappers to initialize entire ecosystems easily._

| Package | Description | Links |
|---------|-------------|-------|
| **`auth`** | Centralized identity and authentication abstraction. | [Overview](auth-Overview) <br> [How-To](auth-HowTo) |
| **`auth-firebase`** | Firebase Authentication adapter. | [Overview](auth-firebase-Overview) <br> [How-To](auth-firebase-HowTo) |
| **`auth-supabase`** | Supabase Authentication adapter. | [Overview](auth-supabase-Overview) <br> [How-To](auth-supabase-HowTo) |
| **`cloudwrapper`** | Unified entry point to initialize multiple cloud adapters. | [Overview](cloudwrapper-Overview) <br> [How-To](cloudwrapper-HowTo) |
| **`cloudwrapper-firebase`** | Firebase ecosystem wrapper. | [Overview](cloudwrapper-firebase-Overview) <br> [How-To](cloudwrapper-firebase-HowTo) |
| **`cloudwrapper-supabase`** | Supabase ecosystem wrapper. | [Overview](cloudwrapper-supabase-Overview) <br> [How-To](cloudwrapper-supabase-HowTo) |

