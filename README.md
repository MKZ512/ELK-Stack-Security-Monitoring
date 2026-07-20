# Security Monitoring & Enterprise Log Ingestion via ELK Stack

##  Project Overview
This project demonstrates the design and implementation of a centralized logging pipeline using the **ELK Stack (Elasticsearch, Logstash, Kibana)**. The goal was to build a scalable open-source SIEM alternative capable of ingesting diverse system logs, parsing them into structured data, and building actionable security dashboards for proactive threat hunting.

##  Lab Architecture & Components
- **SIEM Pipeline:** ELK Stack (Self-Hosted / Dockerized Deployment)
  - **Elasticsearch:** Distributed search and analytics engine for storing security datasets.
  - **Logstash:** Server-side data processing pipeline to ingest and parse raw logs.
  - **Kibana:** Visualization dashboard for security analysts.
- **Log Shippers:** Winlogbeat & Filebeat
- **Monitored Endpoints:** Windows Servers & Linux Systems

##  Step-by-Step Implementation

### Phase 1: ELK Stack Deployment
1. Provisioned the foundational infrastructure and deployed **Elasticsearch** and **Kibana**, ensuring secure inter-node communications.
2. Configured **Logstash** listener pipelines on port `5044` to receive incoming beats traffic.

### Phase 2: Pipeline Engineering & Data Parsing
1. Designed custom **Logstash configuration files** consisting of Input, Filter, and Output stages.
2. Utilized **Grok filters** and regular expressions (Regex) within Logstash to break down unstructured syslog strings into normalized JSON fields (e.g., separating timestamps, source IPs, and severity levels).
3. Structured indices with appropriate mappings in Elasticsearch to maximize search speeds.

### Phase 3: Endpoint Log Shipping
1. Installed and optimized **Winlogbeat** on Windows targets to selectively ship Event ID channels (Security, System, application).
2. Deployed **Filebeat** on Linux nodes to monitor authentication logs (`/var/log/auth.log`).

##  Kibana Security Dashboards
Built an operational **Incident Response Dashboard** in Kibana featuring:
- Live tracking of SSH brute-force attempts map visualizations (via GeoIP filters in Logstash).
- High-level charts detailing failed vs. successful user authentications.
- System health monitoring tracking log generation volume spikes.

##  Key Takeaways & Skills Demonstrated
- Deep understanding of open-source SIEM infrastructure and data pipeline design.
- Hands-on experience with **Logstash Grok parsing** and data normalization.
- Proficiency with Lucene queries and **Kibana Lens** for security analysis.
- Log management lifecycle planning from collection to visualization.
