# Core Documentation

![Core Logo](assets/logo.png)

Welcome to the Core documentation. Below is the directory of all available packages grouped by their ecosystem family.

## Architecture Overview

```mermaid
flowchart TD
    classDef data fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px,color:#000
    classDef queue fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#000
    classDef cloud fill:#f3e5f5,stroke:#4a148c,stroke-width:2px,color:#000
    classDef api fill:#e0f7fa,stroke:#006064,stroke-width:2px,color:#000
    classDef ai fill:#fffde7,stroke:#f57f17,stroke-width:2px,color:#000
    classDef ui fill:#f1f8e9,stroke:#33691e,stroke-width:2px,color:#000
    classDef abstraction fill:#fff,stroke:#333,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    classDef foundation fill:#eceff1,stroke:#37474f,stroke-width:2px,color:#000

    subgraph AI_Ecosystem ["🧠 AI & Intelligent Agents"]
        ai([🧩 ai]):::abstraction
        ai_gemini[✨ ai-gemini]:::ai
        ai --- ai_gemini
    end

    subgraph UI_Ecosystem ["🎨 User Interface (UI)"]
        ui_pkg([🧩 ui]):::abstraction
        ui_form[📝 ui-form]:::ui
        ui_form_react[⚛️ ui-form-react]:::ui
        ui_list[📊 ui-list]:::ui
        ui_list_react[⚛️ ui-list-react]:::ui
        
        ui_pkg --- ui_form & ui_list
        ui_form --- ui_form_react
        ui_list --- ui_list_react
    end

    subgraph API_Ecosystem ["🌐 APIs & Web Servers"]
        api_pkg([🧩 api]):::abstraction
        api_client[📡 api-client]:::api
        api_server[🖥️ api-server]:::api
        api_server_express[🚀 api-server-express]:::api
        backend_rest[🔌 backend-restapi]:::api
        gateway_upstream[🔀 gateway-upstream-express]:::api
        
        api_pkg --- api_client & api_server & backend_rest
        api_server --- api_server_express
        api_server --- gateway_upstream
    end

    subgraph Cloud_Ecosystem ["☁️ Auth & Cloud"]
        cloudwrapper([🧩 cloudwrapper]):::abstraction
        auth([🧩 auth]):::abstraction
        cloudwrapper_fb[🔥 cloudwrapper-firebase]:::cloud
        cloudwrapper_sb[⚡ cloudwrapper-supabase]:::cloud
        auth_fb[🔥 auth-firebase]:::cloud
        auth_sb[⚡ auth-supabase]:::cloud
        auth_basic[🔑 auth-basic]:::cloud
        auth_oidc[🆔 auth-oidc]:::cloud
        auth_pocket[📦 auth-pocketbase]:::cloud
        
        cloudwrapper --- cloudwrapper_fb & cloudwrapper_sb
        auth --- auth_fb & auth_sb & auth_basic & auth_oidc & auth_pocket
    end

    subgraph Messaging_Ecosystem ["📨 Queue & Messaging"]
        queue([🧩 queue]):::abstraction
        messaging([🧩 messaging]):::abstraction
        queue_amqp[🐇 queue-amqp]:::queue
        queue_aws[☁️ queue-aws]:::queue
        queue_gcp[🌐 queue-gcp]:::queue
        messaging_fb[🔥 messaging-firebase]:::queue
        
        queue --- queue_amqp & queue_aws & queue_gcp
        messaging --- messaging_fb
    end

    subgraph Data_Ecosystem ["🗄️ Storage, Data & Cache"]
        backend([🧩 backend]):::abstraction
        storage([🧩 storage]):::abstraction
        cache([🧩 cache]):::abstraction
        
        backend_fs[🔥 backend-firestore]:::data
        backend_pg[🐘 backend-postgres]:::data
        backend_sq[🗃️ backend-sqlite]:::data
        backend_mig[📦 backend-migrations]:::data
        storage_fb[🔥 storage-firebase]:::data
        storage_s3[☁️ storage-s3]:::data
        storage_sb[⚡ storage-supabase]:::data
        storage_loc[📁 storage-local]:::data
        cache_redis[❤️ cache-redis]:::data
        
        backend --- backend_fs & backend_pg & backend_sq & backend_mig
        storage --- storage_fb & storage_s3 & storage_sb & storage_loc
        cache --- cache_redis
    end

    subgraph Foundations_Ecosystem ["🏗️ Foundations"]
        core([⚙️ core]):::foundation
        types([⚙️ types]):::foundation
        log([⚙️ log]):::foundation
        worker([⚙️ worker]):::foundation
        i18n([⚙️ i18n]):::foundation
        testing([⚙️ testing]):::foundation
    end

    worker -. "polls" .-> queue
    backend -. "maps" .-> core
    api_client -. "requests" .-> api_server
    cloudwrapper -. "bootstraps" .-> backend & storage & auth
    ui_form_react -. "renders" .-> core
```

## Foundations
_Base packages handling memory objects, logging, localization, testing, and background worker structures._

| Package | Description | Links |
|---------|-------------|-------|
| **`core`** | The foundation of the framework providing in-memory business objects. | [Overview](core-Overview) <br> [How-To](core-HowTo) |
| **`log`** | Centralized, flexible logging system with custom adapters. | [Overview](log-Overview) <br> [How-To](log-HowTo) |
| **`worker`** | Toolkit for building daemon processes and reporting progress. | [Overview](worker-Overview) <br> [How-To](worker-HowTo) |
| **`i18n`** | Multi-language internationalization registry. | [Overview](i18n-Overview) <br> [How-To](i18n-HowTo) |
| **`i18n-en`** | English language definitions and dictionary pack. | [Overview](i18n-en-Overview) <br> [How-To](i18n-en-HowTo) |
| **`i18n-fr`** | French language definitions and dictionary pack. | [Overview](i18n-fr-Overview) <br> [How-To](i18n-fr-HowTo) |
| **`testing`** | Comprehensive test suite helpers and object mocking utilities. | [Overview](testing-Overview) <br> [How-To](testing-HowTo) |
| **`types`** | Shared contracts, types, interfaces, and exceptions for Core. | [Overview](types-Overview) <br> [How-To](types-HowTo) |

## Storage, Data & Cache
_Adapters for relational databases, NoSQL databases, distributed cache, and blob storage._

| Package | Description | Links |
|---------|-------------|-------|
| **`backend`** | Persistence layer abstracting database operations. | [Overview](backend-Overview) <br> [How-To](backend-HowTo) |
| **`backend-firestore`** | Google Cloud Firestore database adapter. | [Overview](backend-firestore-Overview) <br> [How-To](backend-firestore-HowTo) |
| **`backend-postgres`** | PostgreSQL database adapter (Supabase & RDS). | [Overview](backend-postgres-Overview) <br> [How-To](backend-postgres-HowTo) |
| **`backend-sqlite`** | Local SQLite database adapter for testing. | [Overview](backend-sqlite-Overview) <br> [How-To](backend-sqlite-HowTo) |
| **`backend-migrations`** | Database schema version control and migration runner. | [Overview](backend-migrations-Overview) <br> [How-To](backend-migrations-HowTo) |
| **`storage`** | Unified file and blob storage abstraction. | [Overview](storage-Overview) <br> [How-To](storage-HowTo) |
| **`storage-firebase`** | Firebase Cloud Storage adapter. | [Overview](storage-firebase-Overview) <br> [How-To](storage-firebase-HowTo) |
| **`storage-s3`** | AWS S3 and S3-compatible storage adapter. | [Overview](storage-s3-Overview) <br> [How-To](storage-s3-HowTo) |
| **`storage-supabase`** | Supabase Storage adapter. | [Overview](storage-supabase-Overview) <br> [How-To](storage-supabase-HowTo) |
| **`storage-local`** | Local filesystem storage adapter. | [Overview](storage-local-Overview) <br> [How-To](storage-local-HowTo) |
| **`cache`** | Centralized interface for high-performance memory caching. | [Overview](cache-Overview) <br> [How-To](cache-HowTo) |
| **`cache-redis`** | Redis adapter for shared memory caching. | [Overview](cache-redis-Overview) <br> [How-To](cache-redis-HowTo) |

## Queue & Messaging
_Asynchronous message queuing, broker integrations, and multi-channel notifications._

| Package | Description | Links |
|---------|-------------|-------|
| **`queue`** | Central queue and message broker abstraction. | [Overview](queue-Overview) <br> [How-To](queue-HowTo) |
| **`queue-amqp`** | AMQP 0-9-1 adapter for RabbitMQ integration. | [Overview](queue-amqp-Overview) <br> [How-To](queue-amqp-HowTo) |
| **`queue-aws`** | Amazon SQS adapter for serverless queueing. | [Overview](queue-aws-Overview) <br> [How-To](queue-aws-HowTo) |
| **`queue-gcp`** | Google Cloud Pub/Sub adapter for global messaging. | [Overview](queue-gcp-Overview) <br> [How-To](queue-gcp-HowTo) |
| **`messaging`** | Unified abstraction for sending emails, SMS, and pushes. | [Overview](messaging-Overview) <br> [How-To](messaging-HowTo) |
| **`messaging-firebase`** | Firebase Cloud Messaging adapter. | [Overview](messaging-firebase-Overview) <br> [How-To](messaging-firebase-HowTo) |

## Auth & Cloud
_Centralized identity management, authentication systems, and cloud ecosystem bootstrapping wrappers._

| Package | Description | Links |
|---------|-------------|-------|
| **`auth`** | Centralized identity and authentication abstraction. | [Overview](auth-Overview) <br> [How-To](auth-HowTo) |
| **`auth-basic`** | Basic and API-key identity adapter. | [Overview](auth-basic-Overview) <br> [How-To](auth-basic-HowTo) |
| **`auth-firebase`** | Firebase Authentication adapter. | [Overview](auth-firebase-Overview) <br> [How-To](auth-firebase-HowTo) |
| **`auth-supabase`** | Supabase Authentication adapter. | [Overview](auth-supabase-Overview) <br> [How-To](auth-supabase-HowTo) |
| **`auth-oidc`** | OpenID Connect (OIDC) identity provider adapter. | [Overview](auth-oidc-Overview) <br> [How-To](auth-oidc-HowTo) |
| **`auth-pocketbase`** | PocketBase authentication and database adapter. | [Overview](auth-pocketbase-Overview) <br> [How-To](auth-pocketbase-HowTo) |
| **`cloudwrapper`** | Unified entry point to initialize multiple cloud adapters. | [Overview](cloudwrapper-Overview) <br> [How-To](cloudwrapper-HowTo) |
| **`cloudwrapper-firebase`** | Firebase ecosystem wrapper. | [Overview](cloudwrapper-firebase-Overview) <br> [How-To](cloudwrapper-firebase-HowTo) |
| **`cloudwrapper-supabase`** | Supabase ecosystem wrapper. | [Overview](cloudwrapper-supabase-Overview) <br> [How-To](cloudwrapper-supabase-HowTo) |

## APIs & Web Servers
_Framework for developing RESTful APIs, HTTP controllers, and web routing gateways._

| Package | Description | Links |
|---------|-------------|-------|
| **`api`** | Modern API request/response structures and standard handlers. | [Overview](api-Overview) <br> [How-To](api-HowTo) |
| **`api-client`** | Centralized HTTP API client for consuming Core services. | [Overview](api-client-Overview) <br> [How-To](api-client-HowTo) |
| **`api-server`** | Abstract web server controller and router engine. | [Overview](api-server-Overview) <br> [How-To](api-server-HowTo) |
| **`api-server-express`** | Express.js adapter for Core API servers. | [Overview](api-server-express-Overview) <br> [How-To](api-server-express-HowTo) |
| **`gateway-upstream-express`** | Express middleware routing to upstream service instances. | [Overview](gateway-upstream-express-Overview) <br> [How-To](gateway-upstream-express-HowTo) |
| **`backend-restapi`** | REST API-backed data persistence adapter. | [Overview](backend-restapi-Overview) <br> [How-To](backend-restapi-HowTo) |
| **`backend-restapi-recipes`** | Reusable pre-packaged backend endpoints and logic recipes. | [Overview](backend-restapi-recipes-Overview) <br> [How-To](backend-restapi-recipes-HowTo) |

## AI & Intelligent Agents
_Natural language processing interface supporting generative AI models and embeddings._

| Package | Description | Links |
|---------|-------------|-------|
| **`ai`** | Unified AI abstraction for text generation, embeddings, and chat. | [Overview](ai-Overview) <br> [How-To](ai-HowTo) |
| **`ai-gemini`** | Google Gemini adapter for the Core AI system. | [Overview](ai-gemini-Overview) <br> [How-To](ai-gemini-HowTo) |

## Developer Tools & Studio
_Toolkits for local command line execution, live modeling environments, and GitHub automation._

| Package | Description | Links |
|---------|-------------|-------|
| **`app`** | Unified application container and startup lifecycle runner. | [Overview](app-Overview) <br> [How-To](app-HowTo) |
| **`core-cli`** | Developer command-line tool suite for project management. | [Overview](core-cli-Overview) <br> [How-To](core-cli-HowTo) |
| **`studio`** | Local developer visual environment and modeling dashboard. | [Overview](studio-Overview) <br> [How-To](studio-HowTo) |
| **`code`** | Dynamic code compilation and script execution engine. | [Overview](code-Overview) <br> [How-To](code-HowTo) |
| **`code-github`** | GitHub API adapter for workspace integration. | [Overview](code-github-Overview) <br> [How-To](code-github-HowTo) |

## User Interface (UI)
_Reusable component architectures, dynamic validation layouts, and React list components._

| Package | Description | Links |
|---------|-------------|-------|
| **`ui`** | Shared visual tokens and user interface abstractions. | [Overview](ui-Overview) <br> [How-To](ui-HowTo) |
| **`ui-form-react`** | React components for building and rendering dynamic forms. | [Overview](ui-form-react-Overview) <br> [How-To](ui-form-react-HowTo) |
| **`ui-list`** | Dynamic list, grid, and data-table layout models. | [Overview](ui-list-Overview) <br> [How-To](ui-list-HowTo) |
| **`ui-list-react`** | React components for building and rendering lists and data grids. | [Overview](ui-list-react-Overview) <br> [How-To](ui-list-react-HowTo) |

