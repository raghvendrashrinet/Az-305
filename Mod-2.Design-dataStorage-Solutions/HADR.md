### HADR options across all three Azure SQL deployment

- `Azure SQL Database` : --> `Active Geo-Replication`
    - Continuously replicates a single database to readable secondaries in another region, with manual failover per database.
    - Secondary max upto 4
 
 - `Azure SQL Database` : —->  `Failover Groups`
    - Automatically fails over one or more databases together to a secondary region while keeping the same connection string
---

 - `Azure SQL Managed Instance`  — Failover Groups

---
- `SQL Server on Azure VM`
   - `Always On Availability Groups (AG)`
      - multi-region 
   - `Failover Cluster Instance (FCI)`
      - for single region failure, and also  requires shared storage
   - `Log Shipping`
        - Periodically backs up and restores transaction logs to a standby VM as a simple, low-cost, manual DR option with higher RPO/RTO.
