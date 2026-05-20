# Commerce Distribution & Financial Synchronization System Architecture

> 💡 **Professional Project Note:** This repository showcases the system architecture and core components designed, implemented, and maintained by me during my professional tenure. It represents a production-grade system optimized for real-world cost constraints and high-throughput scalability. Sensitive configuration keys and proprietary company identifiers have been abstracted to comply with security standards.

## Overview
The Commerce Distribution System is an enterprise-grade order, inventory, and financial integration platform. It orchestrates bidirectional data flows between fragmented marketplace systems, third-party logistics (3PL) warehouse partners, and legacy accounting backends. 

The architecture is built to solve severe downstream licensing constraints, reliably processing **200,000+ daily orders** while maintaining near-real-time data consistency and high system availability.

---

## Strategic Cost Engineering Achievements

Unlike standard backend architectures that purely solve for data transport, this system was specifically engineered to bypass heavy vendor monetization bottlenecks:
1. **Upstream (WMS Seat License Compression):** Intercepted expensive per-user licensing fees from the WMS vendor by building a reverse-engineered UI Adapter that multiplexes multi-user access through a single-user authenticated license channel.
2. **Downstream (Finance Transaction Volume Compression):** Eliminated catastrophic line-item API injection costs from the legacy Finance ERP by designing a high-volume aggregation engine that acts as the financial Single Source of Truth (SSOT).

---

## System Architecture Diagram

The platform splits operations into two macro pipelines:
* **Outbound Flow:** Ingesting consumer demands from marketplaces, routing them through localized warehouse engines, and dispatching pick/pack commands to 3PL partners.
* **Inbound Flow:** Consuming asynchronous status webhooks from external warehouses, executing financial data aggregation, balancing general ledgers, and piping reconciled transactions to legacy accounting systems.

```mermaid
flowchart TB
    subgraph outbound["🔴 OUTBOUND FLOW: Marketplace → External WMS"]
        MP["<b>Marketplace Adapter</b><br/>Order Ingestion<br/>───────────<br/>#1"]
        OMS["<b>Order Management<br/>System</b><br/>Order Routing & Logic<br/>───────────<br/>#2"]
        WMSM["<b>WMS Middleware</b><br/>Golang + Concurrency<br/>1000+ orders/sec<br/>───────────<br/>#3"]
        WMSUI["<b>Adapter UI Proxy</b><br/>User Identity Pooling<br/>Custom ACL Engine<br/>───────────<br/>#4a"]
        WMSERP["<b>WMS ERP System</b><br/>Python Engine<br/>Single-User Session<br/>───────────<br/>#4b"]
        WMSC["<b>WMS Connector</b><br/>Python Django<br/>External Integration<br/>───────────<br/>#5"]
        EXTWMS["<b>External WMS<br/>Partner</b><br/>3PL Warehouse<br/>───────────"]
        
        MP -->|direct| OMS
        OMS -->|pubsub| WMSM
        WMSM -->|xmlrpc| WMSERP
        WMSUI -->|single-session rpc| WMSERP
        WMSERP -->|pubsub| WMSC
        WMSC -->|rest api| EXTWMS
    end
    
    EXTWMS -.rest webhook.-> APIGW
    
    subgraph inbound["🟢 INBOUND FLOW: External WMS → Financial System"]
        APIGW["<b>API Gateway</b><br/>Kong Gateway<br/>Webhook Ingestion<br/>───────────<br/>#6"]
        WMSC2["<b>WMS Connector</b><br/>Status Deduplication<br/>───────────<br/>#5"]
        WMSERP2["<b>WMS ERP System</b><br/>Fulfillment Sync<br/>───────────<br/>#4b"]
        FINA["<b>Finance ERP<br/>Adapter</b><br/>Python Aggregator<br/>SSOT Merging Engine<br/>───────────<br/>#7"]
        WMSM2["<b>WMS Middleware</b><br/>Inventory Reconcile<br/>───────────<br/>#3"]
        OMS2["<b>Order Management<br/>System</b><br/>Status Updates<br/>───────────<br/>#2"]
        FINC["<b>Finance ERP<br/>Connector</b><br/>PHP Legacy Bridge<br/>───────────<br/>#8"]
    end
    
    FINC --> FINDB["<b>Finance ERP<br/>Legacy System</b><br/>General Ledger DB"]
    
    style MP fill:#E6F1FB,stroke:#185FA5,stroke-width:2px,color:#042C53
    style OMS fill:#E1F5EE,stroke:#0F6E56,stroke-width:2px,color:#04342C
    style WMSM fill:#FAECE7,stroke:#993C1D,stroke-width:2px,color:#4A1B0C
    style WMSUI fill:#FFF9E6,stroke:#D4AF37,stroke-width:2px,color:#5C4308
    style WMSERP fill:#EEEDFE,stroke:#534AB7,stroke-width:2px,color:#26215C
    style WMSC fill:#EAF3DE,stroke:#3B6D11,stroke-width:2px,color:#173404
    style EXTWMS fill:#F1EFE8,stroke:#5F5E5A,stroke-width:2px,color:#2C2C2A
    
    style APIGW fill:#E6F1FB,stroke:#185FA5,stroke-width:2px,color:#042C53
    style WMSC2 fill:#EAF3DE,stroke:#3B6D11,stroke-width:2px,color:#173404
    style WMSERP2 fill:#EEEDFE,stroke:#534AB7,stroke-width:2px,color:#26215C
    style WMSM2 fill:#FAECE7,stroke:#993C1D,stroke-width:2px,color:#4A1B0C
    style OMS2 fill:#E1F5EE,stroke:#0F6E56,stroke-width:2px,color:#04342C
    style FINA fill:#FAEEDA,stroke:#854F0B,stroke-width:2px,color:#412402
    style FINC fill:#FBEAF0,stroke:#993556,stroke-width:2px,color:#4B1528
    style FINDB fill:#F1EFE8,stroke:#5F5E5A,stroke-width:2px,color:#2C2C2A
    
    style outbound fill:none,stroke:#2C3E50,stroke-width:2px,stroke-dasharray:5
    style inbound fill:none,stroke:#2C3E50,stroke-width:2px,stroke-dasharray:5
```

---

## Service Inventory

### 1. Marketplace Adapter
* **Responsibility**: Multi-channel raw order ingestion, JSON schema normalization (Tokopedia, Shopee, Lazada, etc.), and initial data validation.

### 2. Order Management System (OMS)
* **Responsibility**: High-level business rule orchestration. Manages order status lifecycles, cross-warehouse distribution algorithms, and multi-item split fulfillment logic.

### 3. WMS Middleware (Golang)
* **Responsibility**: A high-concurrency stream-processing layer handling intensive object translations. Utilizes Golang's native goroutine worker pools to sustain a massive throughput threshold (1000+ orders/second) without exhausting systemic memory. Combines request batching with XML-RPC connection pools to interface safely with core warehouse nodes.

### 4. Adapter UI Proxy (Internal Web App)
* **The Challenge**: The downstream WMS ERP vendor charges licensing fees on a restrictive per-user-seat basis. Deploying native seats to hundreds of warehouse ground operators was financially unviable.
* **The Solution**: Built an internal micro-frontend application that mirrors the capabilities, forms, and workflows of the native WMS ERP. This application intercepts client requests, shifts the Access Control List (ACL) and role permissions to its own local domain, and handles downstream communications through **one single-user master license session**.

### 5. WMS ERP System (Python Engine)
* **Responsibility**: Core inventory management engine. Processes incoming automated payloads from the *WMS Middleware* alongside manual inventory updates proxied securely from the *Adapter UI*.

### 6. WMS Connector (Python Django)
* **Responsibility**: Third-party interface proxy. Handles custom payload packaging (REST, SOAP, or GraphQL), state polling fallback routines, and automated authorization handshake tracking to communicate cleanly with external 3PL providers.

### 7. API Gateway (Kong)
* **Responsibility**: Secure boundary enforcement for incoming payloads. Orchestrates public webhook validation, cryptographically verifies signatures coming from external 3PL entities, applies strict rate-limiting caps, and schedules ingestion tasks.

### 8. Finance ERP Adapter (Python Engine)
* **The Challenge**: The downstream legacy accounting system charges transactional infrastructure fees calculated directly against individual line-items injected. Processing 200,000+ separate transactions daily would cause catastrophic licensing overheads and data bottlenecks.
* **The Solution**: Formulated a dedicated database aggregation service that buffers granular transactions, maps underlying inventory cost allocations, and safely **merges transactions** into singular consolidated data structures. This component effectively functions as the financial **Single Source of Truth (SSOT)** for unmerged transactional data lineages.
* **Reconciliation Strategy**: Hosts high-volume payment lookup pipelines that allow back-office financial teams to comfortably run bank statement settlements directly against custom aggregated records.

### 9. Finance ERP Connector (PHP Legacy Bridge)
* **Responsibility**: Legacy protocol integration bridge. Consumes consolidated data blocks from the *Finance ERP Adapter* and translates structural arrays into target General Ledger (GL) formats to execute automated bookkeeping entries safely.

---

## Technology Stack Summary

| Layer | Service Component | Core Technology | Strategic Capability |
| :--- | :--- | :--- | :--- |
| **Ingress Control** | API Gateway | Kong Gateway | Webhook signature check, structural validation, rate-limiting |
| **B2B Integration** | WMS Connector | Python Django | Third-party REST/SOAP endpoint abstractions |
| **Core Storage Logic** | WMS ERP System | Python Engine | Core database transaction schemas, state controls |
| **Licensing Control** | Adapter UI Proxy | Custom Web Stack | Reverse-engineered views, user pooling, localized ACL |
| **High-Throughput** | WMS Middleware | Golang Core | Worker pools, XML-RPC connection pooling, 1000+/sec batching |
| **Data Aggregation** | Finance ERP Adapter | Python Engine | Transaction grouping, heavy multi-table lookups, financial SSOT |
| **Legacy Bridge** | Finance ERP Connector | PHP Core | Intermediary interface translation for outdated databases |

---

## Data Consistency & Reliability Engineering

### Distributed Invalidation Guarantees
* **At-Least-Once Delivery**: Messages committed onto broker queues (RabbitMQ/Kafka) are designated as persistent to survive immediate broker failures.
* **Transactional Idempotency**: Structural payloads are fingerprinted with deterministic keys derived from unique system order hashes. Double processing across boundaries returns early safe acknowledgments.
* **Fault Isolation via DLQ**: Poison-pill messages, inventory discrepancies, or un-mergeable line items are shifted out of core lines into dedicated Dead-Letter Queues (DLQ) for asynchronous manual auditing.

### Performance Indicators
* **Systemic Throughput:** Concurrency layers regularly achieve a high processing scale threshold (1000+ orders/second during intense promo intervals).
* **Boundary Latency:** Ingress filters p50 latencies evaluate below 200ms, and p99 metrics stay securely under 1000ms.
* **End-to-End Tracking:** Propagation lag for transactional state handoffs through asynchronous pub-sub structures takes less than 5 seconds to surface completely.

---

## Core Personal Ownership & Maintenance

Apart from the upstream Marketplace Adapter and OMS components (Services #1 & #2), I am the **Primary Engineer, System Architect, and Active Maintainer** for the remaining 80% of this distributed ecosystem (Services #3 through #9):

*   **Architected the Finance ERP Adapter Engine:** Designed and implemented the transaction aggregation layer, enabling complex multi-table data merging and high-volume lookup pipelines that serve as the financial Single Source of Truth (SSOT).
*   **Engineered the Adapter UI Proxy Model:** Built the localized Web App and custom Access Control List (ACL) engine from scratch, successfully implementing identity pooling to collapse hundreds of warehouse operator roles into a single-user master license session.
*   **Optimized the WMS Middleware (Golang Core):** Developed and continuously maintained the concurrent pipeline using goroutine worker pools, channel multiplexing, and XML-RPC connection pooling to easily sustain 1,000+ orders/second processing thresholds.
*   **Led Backend Integration & Legacy Modernization:** Developed the WMS ERP Python data schemas and engineered the Finance ERP Connector PHP Bridge, ensuring cross-system eventual consistency and real-time database updates without deadlocks.
```
