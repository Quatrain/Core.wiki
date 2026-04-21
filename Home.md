# Quatrain Core Documentation

Welcome to the Quatrain Core documentation. Below is the directory of all available packages grouped by their ecosystem family.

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

