# Professional Experience

## First Object (Contracting for Samsung Electronics)

### Server Engineer

**Duration:** August 2015 – July 2019

#### Project 1: Samsung+ (Samsung Members) – Consumer Loyalty Platform

- Developed backend microservices for the Samsung+ consumer loyalty platform.
- Designed and implemented REST APIs using Java and Spring Boot.
- Developed content delivery microservices using Magnolia CMS and Elasticsearch on AWS.
- Developed custom data migration services to migrate large volumes of user data from legacy systems to Apache Cassandra.

**Technologies:** Java, Spring Boot, REST APIs, Magnolia CMS, Elasticsearch, Apache Cassandra, Redis, AWS (EC2, SNS, SQS, S3).

#### Project 2: Samsung GearHub – B2B Wearable Platform

- Developed the initial proof of concept (POC) on the Tizen platform using C to collect biometric and sensor data from Samsung wearable devices, including HRM, HRV, sleep, accelerometer, and location data.
- Developed backend services to ingest, process, and fine-tune biometric and sensor data from wearable devices.
- Developed dashboards and charts to visualize individual users' sleep patterns, heart rate, and other biometric data.
- Implemented location data visualization and server-side geofencing using geospatial queries to generate location-based alerts and trigger IoT device integration workflows.
- Integrated OpenStreetMap, Leaflet, Google Maps, and HERE Maps for geocoding and location data visualization.
- Evolved the initial POC into a globally deployed serverless backend across multiple AWS regions using API Gateway, Lambda, and DynamoDB.
- Developed a custom indoor positioning solution using beacon technology for proximity detection and contributed to wearable-based contact tracing solutions.
- Evolved the serverless POC into a production-grade platform using Java Spring Boot microservices and MongoDB Atlas, with containerized services deployed on Amazon ECS.
- Designed multi-tenant data services using MongoDB Atlas to store and manage wearable sensor, biometric, and location data for enterprise customers.
- Developed IoT applications using MQTT for device communication and integration.
- Used Apache Kafka and Amazon Kinesis for streaming data ingestion, event processing, and asynchronous communication between backend services.
- Implemented real-time stream processing pipelines using Apache Flink and Complex Event Processing (CEP) to detect event patterns across wearable sensor and location data.
- Implemented identity and access management (IAM) and single sign-on (SSO) using Keycloak, OAuth 2.0, JWT, and SAML across Samsung's B2B wearable applications, securing access to sensitive health and biometric data.
- Contributed to infrastructure and data security practices, aligning system design and operational controls with HIPAA and CCPA requirements, SOC 2 controls, and NIST security frameworks.
- Collaborated directly with B2B customers to understand their business requirements, identify wearable use cases, and develop customized solutions.
- Implemented customer-specific feature configurations through a configuration service, enabling customized functionality for individual enterprise customers.
- Developed reactive, customer-specific dashboards using Meteor, Handlebars, and MongoDB to visualize wearable data in real time.
- Conducted rapid prototyping and evaluated emerging technologies for production readiness.

**Technologies:** C, Tizen, Java, Spring Boot, MQTT, IoT, MongoDB Atlas, Apache Kafka, Apache Flink, Complex Event Processing (CEP), Keycloak, Docker, AWS (API Gateway, Lambda, DynamoDB, ECS, Kinesis, S3, CDN, SES, ECR, IAM, Route 53, MSK, Flink, Cloudformation), Meteor, Handlebars, Bluetooth Beacons, Geospatial Queries, OpenStreetMap, Leaflet, Google Maps, HERE Maps.

**Security and Authentication:** IAM, SSO, OAuth 2.0, JWT, SAML.

**Security and Compliance Standards:** HIPAA, CCPA, SOC 2, NIST.

## Samsung Electronics America (Full-Time)

### Engineer II, Software Process Engineer

**Duration:** July 2019 – February 2022

#### Project 1: Samsung Podcast

- Developed Node.js backend microservices and REST APIs using the NestJS framework to support the Samsung Podcast platform.
- Developed a custom Content Management System (CMS) using React for managing and publishing podcast content to the Android application.
- Deployed backend microservices on Amazon EKS using Helm charts and Helmfile.
- Contributed to provisioning and configuring AWS infrastructure using Terraform, including container image management with Amazon ECR.
- Automated CI/CD pipelines for deploying single-page React applications using Jenkins, Amazon S3, and CDN.
- Played a key role in scaling and performance optimization across application code and infrastructure components.
- Identified and resolved performance bottlenecks in backend services and underlying cloud infrastructure to improve platform scalability and reliability.
- Participated in PagerDuty on-call rotations, production incident investigation, troubleshooting, and resolution.

**Technologies:** Node.js, NestJS, TypeScript, React, REST APIs, Kubernetes, Helm, Helmfile, Terraform, Jenkins, PagerDuty, AWS (EKS, ECR, RDS, S3, CDN, ElastiCache, Route 53, SNS, SQS, SES).

### Engineer III, Software Process Engineer

**Duration:** March 2022 – January 2025

#### Project 1: Samsung Gaming Hub – Cloud Game Streaming Platform

- Worked on the initial prototype of Samsung's owned-and-operated (O&O) cloud gaming platform for Samsung TVs, targeting end-to-end latency within 100 milliseconds for streaming AAA games from the cloud to TVs.
- Developed a low-latency cloud game streaming platform, delivering sub-100ms end-to-end latency for interactive cloud gameplay.
- Contributed to the development of custom game streaming client and server components using RTSP and WebRTC for low-latency, interactive game streaming.
- Introduced KubeVirt and NVIDIA vGPU technology to run multiple GPU-backed virtual machines on AWS G4dn bare-metal instances, maximizing GPU utilization and optimizing game workload allocation.
- Automated GPU-backed virtual game machine provisioning using KubeVirt across AWS and OCI bare-metal infrastructure.
- Enabled game execution on virtual machines using NVIDIA and AMD GPUs through vGPU and SR-IOV technologies across Windows and Linux environments.
- Integrated NVIDIA Device Plugin and NVIDIA GPU Operator into Kubernetes environments to support GPU resource discovery, allocation, and lifecycle management.
- Automated the creation of optimized EKS and OKE machine images using Packer, including host GPU driver installation and management.
- Automated virtual machine image generation in QCOW2 format using Packer to improve game machine provisioning and deployment efficiency.
- Developed a custom Kubernetes controller in Go to automate host-port allocation and external connectivity for game machines, reducing infrastructure costs.
- Designed, deployed, and operated a Rook and Ceph distributed storage cluster to provide ReadOnlyMany (ROX) persistent volumes for shared game data, addressing limitations in native AWS storage capabilities.
- Extended Puppet Labs' Go-based PVPool controller to leverage Kubernetes volume snapshots, reducing PVC replication time for game data to near-instant and improving game machine provisioning efficiency.
- Containerized game workloads and implemented custom configurations using Wine to enable Windows games to run on Linux environments.
- Designed and implemented multi-region AWS infrastructure using Terraform with a PostgreSQL state backend, addressing high availability, infrastructure security, and regulatory requirements.
- Designed and implemented a federated authentication service using SAML, OpenID Connect (OIDC), and OAuth 2.0, integrating Samsung Account, AWS Cognito, Auth0, and Okta to provide unified sign-in across platform services.
- Led a three-engineer DevOps team responsible for architecting and operating cloud infrastructure for Samsung's GameHub platform, guiding technical design, infrastructure automation, and engineering delivery.

**Technologies:**

- Languages and Runtimes: Node.js, TypeScript, Go, C/C++
- Containerization and Orchestration: Docker, Kubernetes, KubeVirt, EKS, OKE, Kubernetes Operators
- GPU and Virtualization: NVIDIA vGPU, AMD GPUs, SR-IOV, NVIDIA Device Plugin, NVIDIA GPU Operator
- Infrastructure and Automation: Terraform, PostgreSQL, Packer, QCOW2
- Storage: Rook, Ceph, Kubernetes CSI, Persistent Volumes, Volume Snapshots, PVPool
- Cloud: AWS (EKS, EC2 G4dn Bare Metal, ALB, NLB, Cognito), OCI (OKE, Bare Metal)
- Streaming and Networking: RTSP, WebRTC, Host-Port Networking
- Identity and Authentication: SAML, OIDC, OAuth 2.0, Samsung Account, AWS Cognito, Auth0, Okta
- Operating Systems and Compatibility: Windows, Linux, Wine

#### Project 2: Samsung Mini-Games – Interactive Playable Ads Platform

- Developed a VAST-compliant ad service that generates VAST XML ad tags to route Samsung TV ad inventory to a portfolio of interactive mini-games, including Trivia and Ripplash, served as playable ad creatives.
- Integrated the playable ads platform with Samsung TV Plus to deliver interactive advertising campaigns during live TV streaming.
- Developed standalone, lightweight mini-game web applications optimized for Samsung TV performance and remote-control interaction.
- Implemented VAST tracking event handling for impressions, starts, completions, and clicks, feeding engagement data into a real-time analytics pipeline.
- Developed an analytics pipeline using Amazon Kinesis, S3, AWS Glue, and Athena to capture, store, catalog, and query VAST tracking and user engagement events.
- Developed Amazon QuickSight dashboards for monitoring playable ad performance, user engagement, and advertising campaign metrics.
- Developed backend microservices using Node.js, TypeScript, and NestJS.
- Deployed backend services on Amazon EKS using Helm charts and automated build and deployment workflows through GitLab CI/CD.
- Utilized Amazon Aurora, Elasticsearch, Redis, and Apache Kafka as part of the platform's data storage, search, caching, and messaging infrastructure.

**Technologies:**

- Languages and Runtimes: Node.js, TypeScript
- Backend: NestJS, Microservices
- Advertising: VAST, VAST XML, Playable Ads, Ad Tracking, Samsung TV Plus
- Data and Messaging: Amazon Aurora, Elasticsearch, Redis, Apache Kafka
- Analytics: Amazon Kinesis, S3, AWS Glue, Athena, QuickSight
- Containerization and Orchestration: Docker, Kubernetes, EKS, Helm
- CI/CD: GitLab CI/CD

### Staff Engineer, Back-End Server

**Duration:** February 2025 – Present

Worked across multiple engineering teams, providing technical leadership in backend development, cloud infrastructure, DevOps, observability, and production operations.

#### Project 1: Samsung Geny – AI-Powered Movie Recommendation Platform

- Developed an LLM-powered movie recommendation system to enhance user experience through personalized content recommendations.
- Conducted research and development on custom Retrieval-Augmented Generation (RAG) techniques to improve the relevance of movie recommendations.
- Utilized LangChain with Azure OpenAI and OpenAI language models to develop AI-powered content discovery and recommendation capabilities.
- Integrated Azure AI Search and Redis vector stores to support semantic search, vector storage, and efficient information retrieval.

**Technologies:**

- AI and LLM: LangChain, Azure OpenAI, OpenAI, GPT, Retrieval-Augmented Generation (RAG)
- Vector Databases and Search: Azure AI Search, Redis Vector Search

#### Project 2: Stitcher Service – FAST Channel Streaming Platform

- Architected and developed a server-side, ad-supported linear streaming platform (Free Ad-Supported Streaming Television – FAST) for Samsung Smart TVs.
- Designed and built a stateless, cloud-native HLS origin service on Amazon EKS, replacing AWS Elemental MediaTailor Channel Assembly to deliver continuous, CDN-backed live linear channels.
- Implemented channel assembly functionality to generate continuous live streams from looping and scheduled content playlists.
- Implemented server-side ad insertion (SSAI) integration using SCTE-35 markers, generating HLS manifests with ad break opportunities for downstream ad decisioning and insertion services.
- Supported VAST-based advertising workflows, including dynamic ad insertion, slates, and bumpers.
- Designed and implemented a scheduling engine supporting fixed-time-window content blocks within continuously looping channels, with automatic filler coverage and publish-time overrun validation.
- Developed real-time Electronic Program Guide (EPG) generation with multilingual and multi-market program metadata synchronized with live channel playlist state.
- Developed a content management platform using React and TypeScript, enabling Content Operations teams to configure, manage, and publish linear TV channels.
- Enabled live, in-place channel editing, allowing content, overlays, and ad placements to be added, removed, or reordered and republished without interrupting active streams.
- Developed backend microservices using Node.js, TypeScript, and NestJS, with MySQL-backed persistence for channels, playlists, schedules, and content assets.
- Designed and implemented a custom Kubernetes controller with a Channel Custom Resource Definition (CRD) to automate channel provisioning and lifecycle management.
- Implemented a dedicated pod architecture for individual linear TV channels, enabling independent channel deployment and lifecycle management.
- Developed reconciliation logic to synchronize published channel configurations in the database with corresponding Kubernetes custom resources, maintaining consistency between application and infrastructure state.
- Deployed backend and streaming services on Amazon EKS using Helm.

**Technologies:**

- Languages and Runtimes: Node.js, TypeScript
- Backend and Frontend: NestJS, React, Microservices
- Video Streaming and Advertising: HLS, FAST, SSAI, SCTE-35, VAST, EPG, Live Linear Streaming, CDN, AWS Elemental MediaTailor
- Data Storage: MySQL
- Containerization and Orchestration: Docker, Kubernetes, EKS, Helm, Custom Kubernetes Controllers, CRDs

#### Cross-Team Engineering – Platform Infrastructure and DevOps

- Led a zero-downtime Kubernetes platform modernization across seven version upgrades (1.26 to 1.33), defining a staged rollout strategy, per-step validation, and rollback procedures to mitigate production risk.
- Owned CI/CD, infrastructure provisioning, and production operations for distributed services, standardizing deployments through Terraform and Helm and automating recurring incident remediation to reduce operational toil.

**Technologies:** Kubernetes, Amazon EKS, Terraform, Helm, CI/CD.

#### Cross-Team Engineering – Observability and Reliability

- Led the modernization of the existing logging, monitoring, and distributed tracing infrastructure through OpenTelemetry adoption.
- Unified the collection of logs, metrics, and traces across approximately 20 microservices spanning three projects using the OpenTelemetry Collector.
- Consolidated previously separate telemetry collection mechanisms, including Fluent Bit for logs, StatsD for metrics, and AWS X-Ray Daemon for traces, into a unified OpenTelemetry collection pipeline.
- Implemented Prometheus-style metrics scraping through the OpenTelemetry Collector.
- Migrated telemetry storage, dashboards, and alerting from self-managed Graphite and Grafana infrastructure to AWS-managed observability services, including CloudWatch and X-Ray.
- Integrated AWS-managed alerting with PagerDuty for production incident detection and response.
- Decoupled monitoring and alerting infrastructure from the Kubernetes clusters being monitored, ensuring alerting remained operational during cluster-level failures.
- Improved correlation between logs, metrics, and distributed traces, reducing incident investigation and resolution time.
- Reduced operational overhead by retiring separate telemetry agents and self-managed monitoring infrastructure.

**Technologies:** OpenTelemetry, OpenTelemetry Collector, Prometheus, Fluent Bit, StatsD, Graphite, Grafana, AWS CloudWatch, AWS X-Ray, PagerDuty, Distributed Tracing.

#### Cross-Team Engineering – Cloud Cost Optimization

- Identified and implemented AWS infrastructure cost optimization opportunities across multiple engineering teams.
- Reduced internal service network egress costs by 75% by migrating service traffic to VPC endpoints and updating network routing configurations.
- Optimized infrastructure costs through EC2 instance rightsizing and instance selection strategies based on workload requirements.
- Automated the identification and cleanup of idle and unused cloud resources.
- Implemented team-level cloud cost visibility and budget alerts to improve resource accountability and ongoing cost management.

**Technologies:** AWS, EC2, VPC Endpoints, VPC Route Tables, AWS Budgets, Infrastructure Automation.

#### Cross-Team Engineering – Internal AI Developer Infrastructure

- Designed and implemented an internal AI model gateway using LiteLLM to provide centralized access to AI models and AI-assisted engineering tools.
- Integrated Amazon Bedrock-hosted Claude models and access to Codex to support AI-assisted software development workflows.
- Enabled engineering teams to access AI capabilities through centralized infrastructure rather than managing individual model integrations.

**Technologies:** LiteLLM, Amazon Bedrock, Claude, Codex, LLM Gateway.

#### Cross-Team Engineering – Playable Ads Analytics

- Architected and implemented a real-time event processing and analytics pipeline for monitoring playable advertising performance.
- Utilized Amazon Kinesis for event ingestion and Amazon S3 for event data storage.
- Implemented data cataloging and querying capabilities using AWS Glue and Athena.
- Enabled playable ad performance and user engagement reporting through Amazon QuickSight dashboards.

**Technologies:** Amazon Kinesis, S3, AWS Glue, Athena, QuickSight, Real-Time Event Processing, Data Analytics.
