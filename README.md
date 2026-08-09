# TwinDB
Distributed SQL Replication Engine
3-Node Distributed Database System

![Architecture](https://img.shields.io/badge/Architecture-Distributed-blue)
![Database](https://img.shields.io/badge/Database-SQL-informational)
![Cache](https://img.shields.io/badge/Cache-Redis-red)
![Language](https://img.shields.io/badge/Language-Python%20%7C%20Java%20%7C%20C%2B%2B-success)

A custom-built distributed system demonstrating Master-Slave database replication, read-write splitting, and caching across a local area network (LAN). This project simulates a highly scalable backend infrastructure using three physical machines.

## 📐 System Architecture

The system is distributed across three distinct physical nodes, each with a dedicated role:

| Node | Role | Responsibilities | IP Address (Example) |
| :--- | :--- | :--- | :--- |
| **Node 1** | **Master** | Primary SQL Database. Accepts all `WRITE` operations. Coordinates asynchronous data replication to the Slave node. | `192.168.1.101` |
| **Node 2** | **Slave/Replica** | Replicated SQL Database. Accepts all `READ` operations. Ensures eventual consistency with the Master. | `192.168.1.102` |
| **Node 3** | **Client & Cache** | Load Generator and Caching Layer. Intercepts queries, checks cache (Redis) for hits, and routes cache misses to the Slave. Routes writes to the Master. | `192.168.1.103` |

## ✨ Key Features
* **Master-Slave Replication:** Continuous, unidirectional data sync from Master to Slave.
* **Read-Write Splitting:** Application logic strictly routes `INSERT`/`UPDATE`/`DELETE` to Node 1 and `SELECT` to Node 2 or Cache.
* **Caching Layer:** In-memory caching (Redis/Memcached) implemented on the Client side to reduce load on the replica and decrease read latency.
* **Custom Load Generator:** A multi-threaded client application (implementable in Java, C++, or Python) simulating concurrent user requests to benchmark system performance.

## 🛠️ Technology Stack
* **Database:** PostgreSQL or MySQL
* **Cache:** Redis
* **Client Application:** Python, Java, or C++ (utilizing multithreading)
* **Networking:** TCP/IP, LAN (Static IPs configuration)

## 🚀 Getting Started

### 1. Network Preparation
1. Connect all three machines to the same local Wi-Fi/LAN.
2. Assign static IP addresses to all three nodes via your router or OS network settings.
3. Update firewall rules on all machines to allow inbound traffic on your database port (e.g., `5432` for Postgres, `3306` for MySQL) and cache port (e.g., `6379` for Redis).

### 2. Node 1 Setup (Master)
1. Install your chosen SQL database.
2. Configure the database to bind to `0.0.0.0` (listen to all addresses).
3. Create a dedicated replication user with appropriate privileges.
4. Update configuration (e.g., `pg_hba.conf` and `postgresql.conf` for Postgres) to enable logical or physical replication.

### 3. Node 2 Setup (Slave)
1. Install the exact same version of the SQL database.
2. Stop the DB service and perform a base backup from Node 1.
3. Configure the database to run in read-only/replica mode, pointing to Node 1's IP address.
4. Start the service and verify the replication lag/status.

### 4. Node 3 Setup (Client & Cache)
1. Install Redis and ensure the service is running.
2. Clone this repository.
3. Configure the `.env` or configuration file with your static IPs:
   ```env
   MASTER_DB_HOST=192.168.1.101
   SLAVE_DB_HOST=192.168.1.102
   CACHE_HOST=127.0.0.1
   ```
4. Run the load generator script to simulate traffic.

## 📊 Testing & Observation
To verify the system is working correctly:
1. **Replication Check:** Run the load generator to insert 1,000 records into Node 1. Query Node 2 directly to verify all 1,000 records exist.
2. **Cache Hit Ratio:** Observe the logs on Node 3 to see the Cache Hit vs. Cache Miss ratio during high-volume `SELECT` operations.
3. **Performance Metrics:** Measure the latency difference between a Cache Hit, a Cache Miss (Node 2 read), and a Node 1 Write.

## 🔮 Future Enhancements
* Implement **High Availability (HA)** with automatic failover (promoting the Slave to Master if Node 1 goes offline).
* Add a **Load Balancer** (like HAProxy) if scaling to multiple Slave nodes.
* Introduce **Database Sharding** to partition data across multiple Master nodes.
