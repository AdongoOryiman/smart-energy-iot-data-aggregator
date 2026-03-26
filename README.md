# Smart Energy IoT Data Aggregator

## Overview
An event-driven, decoupled IoT data aggregation pipeline designed to monitor continuous power generation. The system ingests high-volume meter readings, evaluates consumption against established baselines, and dynamically routes alerts via an escalation matrix based on anomaly severity.

## Architecture
* **Logic Engine:** n8n (Self-hosted via Docker)
* **State Management:** PostgreSQL
* **Telecom Integrations:** Google Cloud (OAuth2 SMTP), Meta Graph API (WhatsApp Business), Twilio API (Voice/TTS)

## Core Workflows
### 1. High-Volume Ingestion (Workflow A)
* Exposes a secure webhook to receive JSON payloads from edge devices (IoT meters).
* Normalizes incoming data and executes raw SQL inserts into the `raw_readings` table.
* **Performance:** Handles insertions at sub-700ms latency, bypassing n8n's standard item-list bottlenecks.

### 2. Aggregation & Anomaly Routing (Workflow B)
* **CRON Trigger:** Executes hourly database queries.
* **SQL Aggregation:** Joins `raw_readings` with expected baselines in the `meters` table, offloading mathematical heavy lifting to the database engine.
* **Severity Matrix (JavaScript):** Evaluates the delta between expected and actual load.
* **Dynamic Routing:**
  * **Tier 1 (Drift):** Dispatches formatted HTML diagnostic emails via Google SMTP.
  * **Tier 2 (Warning):** Pushes real-time mobile alerts via the Meta WhatsApp API.
  * **Tier 3 (Critical):** Triggers an automated Twilio Text-to-Speech voice call to facility managers for immediate intervention.

## Setup Instructions
1. Clone the repository and configure the `.env` variables for your PostgreSQL container.
2. Import the `workflow_a.json` and `workflow_b.json` files into your n8n instance.
3. Configure OAuth2 credentials for Gmail, and provision API tokens for Meta and Twilio.
4. Execute the schema initialization script (`init.sql`) in your Postgres instance to build the required tables.
