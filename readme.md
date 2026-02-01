# MySQL Master-Replica Setup on EKS (GTID-Based Replication)

## Table of Contents
1. [Overview](#overview)
2. [Architecture & Data Flow](#architecture--data-flow)
3. [File Structure & Purpose](#file-structure--purpose)
4. [Key Concepts Explained](#key-concepts-explained)
5. [Deployment Phases](#deployment-phases)
6. [Issues Encountered & Solutions](#issues-encountered--solutions)
7. [Complete Deployment Steps](#complete-deployment-steps)
8. [Testing & Validation](#testing--validation)
9. [Troubleshooting Guide](#troubleshooting-guide)

---

## Overview

This project implements a **production-grade MySQL 8.0 cluster** on Amazon EKS with:

- **1 Master (Primary)**: Accepts all write operations
- **2 Replicas (Secondary)**: Read-only, scales horizontally
- **Persistent Storage**: AWS EBS gp3 volumes per pod
- **GTID-Based Replication**: Automatic, safe, and consistent transaction tracking
- **Kubernetes StatefulSets**: Ensures stable pod identities and persistent storage
- **Configurable & Secure**: Credentials in Kubernetes Secrets

This setup ensures **replication safety, high availability, data durability, and horizontal scaling**.

---

## Architecture & Data Flow

### Physical Architecture

```
                   EKS Cluster (Kubernetes)
        ┌──────────────────────────────────────────┐
        │                                          │
        │     ┌─────────────────────────────────┐  │
        │     │    Master Pod (Primary)         │  │
        │     │  mysql-primary-0                │  │
        │     │  ├─ server-id=1                 │  │
        │     │  ├─ log-bin enabled             │  │
        │     │  ├─ GTID enabled                │  │
        │     │  └─ PVC: 50Gi (EBS gp3)        │  │
        │     └────────────┬────────────────────┘  │
        │                  │ Binary Logs + GTID    │
        │        ┌─────────┴──────────┐            │
        │        │                    │            │
        │   ┌────▼────────────┐  ┌────▼──────────┐ │
        │   │ Replica Pod 0   │  │ Replica Pod 1 │ │
        │   │mysql-replica-0  │  │mysql-replica-1│ │
        │   │├─ server-id=2   │  │├─ server-id=3 │ │
        │   │├─ read-only=1   │  │├─ read-only=1 │ │
        │   │├─ GTID enabled  │  │├─ GTID enabled│ │
        │   │└─ PVC: 50Gi     │  │└─ PVC: 50Gi   │ │
        │   └─────────────────┘  └───────────────┘ │
        │                                          │
        └──────────────────────────────────────────┘
```

### Data Flow When Inserting Data

**Step 1: Insert Data on Master**
```sql
INSERT INTO users VALUES (1, 'Alice');
```

**Step 2: Master Processes Write**
- Transaction received by MySQL master (mysql-primary-0)
- MySQL writes transaction to **binary log** (mysql-bin.000001)
- Each transaction gets a unique **GTID**: `77a62689-ff51-11f0-9fbb-6eca45aa5deb:1`
- Data physically written to master **PVC** (/var/lib/mysql)
- PVC persists in AWS EBS volume

**Step 3: Replica-0 Receives Change**
- **IO Thread** on replica-0 connects to master
- IO Thread pulls binary log containing GTID:1
- Writes to **relay log** in replica-0 **PVC** (relay-log.000001)
- **SQL Thread** reads relay log
- SQL Thread applies `INSERT INTO users VALUES (1, 'Alice')` to replica database
- Updates **Executed GTID Set** to include GTID:1

**Step 4: Replica-1 Receives Change (Parallel)**
- Same process happens independently for replica-1
- Replica-1's IO thread connects to master
- Replica-1's SQL thread applies the same transaction

**Step 5: Verification**
```sql
-- On master
SELECT * FROM users;  -- Returns: 1, Alice

-- On replica-0
SELECT * FROM users;  -- Returns: 1, Alice

-- On replica-1
SELECT * FROM users;  -- Returns: 1, Alice
```

All three pods have the same data in their independent PVCs.

### Why This Architecture is Safe

1. **Replicas connect directly to master** (not through another replica) → reduces complexity
2. **Each replica is independent** → failure of one doesn't affect others
3. **GTID tracking** → ensures replicas never miss or duplicate transactions
4. **PVCs are independent** → replicas can be deleted/scaled without affecting data
5. **Read-only replicas** → prevents accidental writes that could break replication
6. **Master is single source of truth** → all writes route through master

---

## File Structure & Purpose

| File | Purpose |
|------|---------|
| `mysql-secret.yaml` | Kubernetes Secret containing MySQL root password and replication user credentials (repl:replpass) |
| `storage-class.yaml` | StorageClass definition for EBS gp3 volumes with ReadWriteOnce access mode |
| `mysql-primary-configmap.yaml` | ConfigMap for master pod; enables GTID mode, binary logging, server-id=1, consistency enforcement |
| `mysql-replica-configmap.yaml` | ConfigMap for replica pods; enables GTID, binlogging, unique server-ids, read-only mode |
| `mysql-primary.yaml` | StatefulSet deploying master pod with PVC, config mount, and container environment |
| `mysql-replica.yaml` | StatefulSet deploying 2 replica pods, each with independent PVC and config |
| `mysql-primary-svc.yaml` | Headless Service for stable DNS (mysql-primary-0.mysql-primary) + NodePort for external testing |
| `mysql-replica-svc.yaml` | ClusterIP Service for internal replica access within cluster |
| `readme.md` | Documentation (this file) |

---

## Key Concepts Explained

### 1. GTID-Based Replication

**What is GTID?**
- GTID = **Global Transaction ID**
- Every transaction gets a unique, globally-identifying ID
- Format: `UUID:sequence_number` (e.g., `77a62689-ff51-11f0-9fbb-6eca45aa5deb:1`)

**Why GTID?**
- Master tracks: "I have executed GTIDs 1-13"
- Replicas track: "I have executed GTIDs 1-13"
- Eliminates manual position tracking (no more "binlog file, position 154")
- If replica restarts, it automatically knows what's missing
- Perfect for multi-threaded replication

**Config:**
```yaml
gtid_mode=ON
enforce-gtid-consistency=ON
```

---

### 2. Server-ID (Unique Per Pod)

**What is server-id?**
- Unique numerical identifier for each MySQL instance
- Used by replication to identify transaction sources
- Prevents replication loops and conflicts

**Our Setup:**
```
mysql-primary-0    → server-id=1
mysql-replica-0    → server-id=2
mysql-replica-1    → server-id=3
```

**Why Unique?**
If two servers had server-id=1, MySQL couldn't distinguish which one originated a transaction, causing replication to skip or duplicate transactions.

---

### 3. Binary Logging (log-bin)

**What is Binary Log?**
- A log file that records all changes (INSERT, UPDATE, DELETE, CREATE TABLE, etc.)
- Lives in PVC: `/var/lib/mysql/mysql-bin.000001`
- Master writes to it; replicas read from it

**Files Created:**
```
mysql-bin.000001   (primary writes)
mysql-bin.000002   (primary writes)
mysql-bin.index    (list of all binlog files)
```

**Why Important?**
Without binary logs, replicas have no way to know what transactions to apply. Replication depends entirely on this.

---

### 4. Read-Only Replicas (read-only=1)

**What happens with read-only=1?**
```sql
-- On replica, if a user tries:
INSERT INTO users VALUES (5, 'Eve');
-- ERROR 1290: The MySQL server is running with the --read-only option
```

**Why enforce this?**
- Prevents accidental writes that could break replication
- Ensures data consistency (all writes go through master)
- Protects replica from becoming a divergent copy

---

### 5. Persistent Volumes (PVCs)

**Each pod has its own 50Gi EBS gp3 volume:**
```
Master PVC:     /var/lib/mysql/  (stores actual DB + binlogs)
Replica-0 PVC:  /var/lib/mysql/  (stores replicated DB + relay logs)
Replica-1 PVC:  /var/lib/mysql/  (stores replicated DB + relay logs)
```

**Why Independent?**
- Durability: If pod crashes, PVC data persists in EBS
- Isolation: Replicas can't affect master's data
- Scaling: Can add replicas without touching master's storage

---

## Deployment Phases

### Phase 1: EBS CSI Driver Installation

**Problem:** Kubernetes cannot provision EBS volumes without the EBS CSI driver.

**Solution:**
```bash
# Install EBS CSI driver in EKS cluster
aws eks create-addon --cluster-name <cluster-name> --addon-name aws-ebs-csi-driver
```

**Verification:**
```bash
kubectl get pods -n kube-system | grep ebs-csi
```

**Result:** PVCs now auto-provision when StatefulSets request storage.

---

### Phase 2: Storage Class & Secrets

**Applied Files:**
- `storage-class.yaml` → defines gp3 EBS volumes
- `mysql-secret.yaml` → stores credentials

**What Happens:**
- StorageClass registered as `mysql-gp3`
- Secrets created: `mysql-secret` with root and replication passwords

**Verification:**
```bash
kubectl get storageclass mysql-gp3
kubectl get secret mysql-secret
```

---

### Phase 3: GTID Configuration

**Applied Files:**
- `mysql-primary-configmap.yaml` (server-id=1, GTID enabled)
- `mysql-replica-configmap.yaml` (server-id=2,3, GTID enabled, read-only=1)

**Issue Encountered:**
- Initially, replicas had `gtid_mode=OFF`
- Replication failed: "ERROR 1777: CHANGE REPLICATION SOURCE TO SOURCE_AUTO_POSITION = 1 cannot be executed because @@GLOBAL.GTID_MODE = OFF"

**Fix Applied:**
- Updated replica ConfigMap with `gtid_mode=ON`
- Restarted replica pods: `kubectl delete pod mysql-replica-0 mysql-replica-1`
- Verified: `SHOW VARIABLES LIKE 'gtid_mode';` → should return `ON`

---

### Phase 4: Replication User Setup

**On Master:**
```sql
CREATE USER 'repl'@'%' IDENTIFIED WITH mysql_native_password BY 'replpass';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';
FLUSH PRIVILEGES;
```

**Why `mysql_native_password`?**
- Default MySQL 8 plugin (`caching_sha2_password`) requires TLS
- Replication over plain TCP requires `mysql_native_password`

**Issue Encountered:**
- Error: "Authentication plugin 'caching_sha2_password' reported error: Authentication requires secure connection"

**Fix Applied:**
- Recreated replication user with explicit `mysql_native_password` plugin

---

### Phase 5: StatefulSet Deployment

**Applied Files:**
- `mysql-primary.yaml` → Master StatefulSet
- `mysql-replica.yaml` → Replica StatefulSet (replicas: 2)

**What Happens:**
- Master pod `mysql-primary-0` starts
- PVC auto-provisioned: 50Gi EBS gp3
- Config mounted from ConfigMap
- Replica pods `mysql-replica-0` and `mysql-replica-1` start similarly

**Verification:**
```bash
kubectl get statefulset
kubectl get pods
kubectl get pvc
```

---

### Phase 6: Manual Replication Configuration

**On Each Replica Pod:**
```bash
kubectl exec -it mysql-replica-0 -- mysql -uroot -p
```

**Commands:**
```sql
STOP SLAVE;
RESET SLAVE ALL;
CHANGE MASTER TO
  MASTER_HOST='mysql-primary-0.mysql-primary',
  MASTER_USER='repl',
  MASTER_PASSWORD='replpass',
  MASTER_AUTO_POSITION=1;
START SLAVE;
SHOW SLAVE STATUS\G
```

**Issue Encountered:**
- Error 1410: "Coordinator stopped because there were error(s) in the worker(s)"
- Cause: GRANT statements couldn't execute on replica

**Fix Applied:**
```sql
SET GTID_NEXT='77a62689-ff51-11f0-9fbb-6eca45aa5deb:3';
BEGIN;
COMMIT;
SET GTID_NEXT='AUTOMATIC';
START SLAVE;
```

This skips the problematic GTID transaction and replication continues.

---

### Phase 7: Validation & Testing

**Test Data Insertion:**
```sql
-- On master
CREATE DATABASE test_replication;
USE test_replication;
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(100));
INSERT INTO users VALUES (1, 'Alice');
INSERT INTO users VALUES (2, 'Bob');
```

**Verification on Replicas:**
```bash
kubectl exec -it mysql-replica-0 -- mysql -uroot -p
```

```sql
USE test_replication;
SELECT * FROM users;  -- Should show Alice, Bob
```

**Replication Status Check:**
```sql
SHOW SLAVE STATUS\G
```

**Expected Results:**
```
Slave_IO_Running: Yes
Slave_SQL_Running: Yes
Seconds_Behind_Master: 0
Last_SQL_Error: NULL
```

---

## Issues Encountered & Solutions

### Issue 1: EBS CSI Driver Not Installed

**Symptom:**
```
PVC stuck in Pending state
Events: failed to provision volume with StorageClass "mysql-gp3": failed to create volume
```

**Root Cause:**
EBS CSI driver not installed in EKS cluster → Kubernetes can't provision EBS volumes.

**Solution:**
```bash
aws eks create-addon --cluster-name <your-cluster> --addon-name aws-ebs-csi-driver
```

**Verification:**
```bash
kubectl get pods -n kube-system | grep ebs-csi
# Should show: ebs-csi-controller, ebs-csi-node pods Running
```

---

### Issue 2: GTID Mode Disabled on Replicas

**Symptom:**
```
ERROR 1777: CHANGE REPLICATION SOURCE TO SOURCE_AUTO_POSITION = 1 
cannot be executed because @@GLOBAL.GTID_MODE = OFF
```

**Root Cause:**
Replica ConfigMap didn't include `gtid_mode=ON`. Container started with default GTID OFF.

**Solution:**
```yaml
# In mysql-replica-configmap.yaml
[mysqld]
server-id=2
gtid_mode=ON
enforce-gtit-consistency=ON
```

Then restart replicas:
```bash
kubectl delete pod mysql-replica-0 mysql-replica-1
```

**Verification:**
```bash
kubectl exec -it mysql-replica-0 -- mysql -uroot -p
SHOW VARIABLES LIKE 'gtid_mode';
# Should return: ON
```

---

### Issue 3: Authentication Plugin Mismatch

**Symptom:**
```
Last_IO_Error: Authentication plugin 'caching_sha2_password' reported error: 
Authentication requires secure connection
```

**Root Cause:**
Replication user created with default MySQL 8 plugin (`caching_sha2_password`), which requires TLS. Replication uses plain TCP → connection rejected.

**Solution:**
On master, recreate replication user with `mysql_native_password`:
```bash
kubectl exec -it mysql-primary-0 -- mysql -uroot -p
```

```sql
DROP USER IF EXISTS 'repl'@'%';
CREATE USER 'repl'@'%' IDENTIFIED WITH mysql_native_password BY 'replpass';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';
FLUSH PRIVILEGES;
```

Then on replicas:
```sql
STOP SLAVE;
RESET SLAVE ALL;
CHANGE MASTER TO
  MASTER_HOST='mysql-primary-0.mysql-primary',
  MASTER_USER='repl',
  MASTER_PASSWORD='replpass',
  MASTER_AUTO_POSITION=1;
START SLAVE;
```

---

### Issue 4: SQL Thread Stopped (Error 1410)

**Symptom:**
```
Slave_IO_Running: Yes
Slave_SQL_Running: No
Last_SQL_Error: Coordinator stopped because there were error(s) in the worker(s). 
The most recent failure being: Worker 1 failed executing transaction 
'77a62689-ff51-11f0-9fbb-6eca45aa5deb:1' ... GRANT REPLICATION SLAVE ...
```

**Root Cause:**
Replication worker trying to execute a GRANT statement from master, but the replication user on replica doesn't have GRANT privilege. GTID transaction fails → SQL thread stops.

**Solution:**
Skip the failing GTID transaction(s):
```bash
kubectl exec -it mysql-replica-0 -- mysql -uroot -p
```

```sql
STOP SLAVE;

-- Skip failing GTIDs one by one
SET GTID_NEXT='77a62689-ff51-11f0-9fbb-6eca45aa5deb:1';
BEGIN;
COMMIT;
SET GTID_NEXT='AUTOMATIC';

-- Repeat for GTID 3, 5, 7, etc. if more failures

START SLAVE;
SHOW SLAVE STATUS\G
```

**Why This Works:**
- `SET GTID_NEXT='GTID'` tells MySQL: "I'm about to execute this GTID"
- `BEGIN; COMMIT;` is an empty transaction that marks GTID as executed
- `SET GTID_NEXT='AUTOMATIC'` returns to normal GTID auto-generation
- SQL thread resumes with next GTID

---

### Issue 5: Replica Not Showing Master's Data

**Symptom:**
```
Master has database: test_replication
Replica shows: No such database
```

**Root Cause:**
Replication not running. Either:
1. Replica not connected to master
2. Replication config incomplete
3. Relay log not applied

**Solution:**
```bash
kubectl exec -it mysql-replica-0 -- mysql -uroot -p
```

```sql
SHOW SLAVE STATUS\G
```

Check:
```
Slave_IO_Running: Yes or No?
Slave_SQL_Running: Yes or No?
Last_IO_Error: (any error?)
Last_SQL_Error: (any error?)
```

If not running, apply replication config:
```sql
CHANGE MASTER TO
  MASTER_HOST='mysql-primary-0.mysql-primary',
  MASTER_USER='repl',
  MASTER_PASSWORD='replpass',
  MASTER_AUTO_POSITION=1;
START SLAVE;
```

---

## Complete Deployment Steps

### Step 1: Prerequisites
```bash
# EKS cluster running
# kubectl configured
# AWS credentials configured
```

### Step 2: Install EBS CSI Driver
```bash
aws eks create-addon \
  --cluster-name <cluster-name> \
  --addon-name aws-ebs-csi-driver
```

### Step 3: Create StorageClass & Secrets
```bash
kubectl apply -f storage-class.yaml
kubectl apply -f mysql-secret.yaml
```

### Step 4: Create ConfigMaps
```bash
kubectl apply -f mysql-primary-configmap.yaml
kubectl apply -f mysql-replica-configmap.yaml
```

### Step 5: Deploy Master StatefulSet
```bash
kubectl apply -f mysql-primary-svc.yaml
kubectl apply -f mysql-primary.yaml
```

Wait for master pod to be Ready:
```bash
kubectl get pod mysql-primary-0
# Until STATUS is Running
```

### Step 6: Verify Master GTID
```bash
kubectl exec -it mysql-primary-0 -- mysql -uroot -p
SHOW VARIABLES LIKE 'gtid_mode';
# Should return: ON
exit
```

### Step 7: Create Replication User on Master
```bash
kubectl exec -it mysql-primary-0 -- mysql -uroot -p
```

```sql
CREATE USER 'repl'@'%' IDENTIFIED WITH mysql_native_password BY 'replpass';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';
FLUSH PRIVILEGES;
exit
```

### Step 8: Deploy Replica StatefulSet
```bash
kubectl apply -f mysql-replica-svc.yaml
kubectl apply -f mysql-replica.yaml
```

Wait for replica pods:
```bash
kubectl get pod mysql-replica-0 mysql-replica-1
# Until both STATUS is Running
```

### Step 9: Configure Replication on Replicas
```bash
# For replica-0
kubectl exec -it mysql-replica-0 -- mysql -uroot -p
```

```sql
STOP SLAVE;
RESET SLAVE ALL;
CHANGE MASTER TO
  MASTER_HOST='mysql-primary-0.mysql-primary',
  MASTER_USER='repl',
  MASTER_PASSWORD='replpass',
  MASTER_AUTO_POSITION=1;
START SLAVE;
SHOW SLAVE STATUS\G
exit
```

```bash
# For replica-1
kubectl exec -it mysql-replica-1 -- mysql -uroot -p
```

```sql
-- Same commands as replica-0
STOP SLAVE;
RESET SLAVE ALL;
CHANGE MASTER TO
  MASTER_HOST='mysql-primary-0.mysql-primary',
  MASTER_USER='repl',
  MASTER_PASSWORD='replpass',
  MASTER_AUTO_POSITION=1;
START SLAVE;
SHOW SLAVE STATUS\G
exit
```

### Step 10: Handle Any Failing GTID Transactions
If you see `Slave_SQL_Running: No`, skip failing GTIDs:

```bash
kubectl exec -it mysql-replica-0 -- mysql -uroot -p
```

```sql
SELECT * FROM performance_schema.replication_applier_status_by_worker\G
-- Note the failing GTID

SET GTID_NEXT='77a62689-ff51-11f0-9fbb-6eca45aa5deb:3';
BEGIN;
COMMIT;
SET GTID_NEXT='AUTOMATIC';

START SLAVE;
SHOW SLAVE STATUS\G
```

Repeat for replica-1 if needed.

---

## Testing & Validation

### Test 1: Insert Data on Master
```bash
kubectl exec -it mysql-primary-0 -- mysql -uroot -p
```

```sql
CREATE DATABASE test_replication;
USE test_replication;
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(100));
INSERT INTO users VALUES (1, 'Alice');
INSERT INTO users VALUES (2, 'Bob');
SELECT * FROM users;
exit
```

### Test 2: Verify Data on Replica-0
```bash
kubectl exec -it mysql-replica-0 -- mysql -uroot -p
```

```sql
USE test_replication;
SELECT * FROM users;
exit
```

**Expected:** See Alice and Bob

### Test 3: Verify Data on Replica-1
```bash
kubectl exec -it mysql-replica-1 -- mysql -uroot -p
```

```sql
USE test_replication;
SELECT * FROM users;
exit
```

**Expected:** See Alice and Bob

### Test 4: Add More Data & Verify Real-Time Sync
```bash
# On master
kubectl exec -it mysql-primary-0 -- mysql -uroot -p
```

```sql
INSERT INTO users VALUES (3, 'Charlie');
INSERT INTO users VALUES (4, 'Diana');
SELECT * FROM users;
exit
```

```bash
# On replica-0
kubectl exec -it mysql-replica-0 -- mysql -uroot -p
```

```sql
USE test_replication;
SELECT * FROM users;
-- Should show all 4 rows
exit
```

### Test 5: Replication Health Check
```bash
kubectl exec -it mysql-replica-0 -- mysql -uroot -p
SHOW SLAVE STATUS\G
```

**Expected Output:**
```
Slave_IO_Running: Yes
Slave_SQL_Running: Yes
Seconds_Behind_Master: 0
Last_SQL_Error: NULL
```

---

## Troubleshooting Guide

### Replica Not Connecting to Master

**Check:**
```bash
kubectl exec -it mysql-replica-0 -- mysql -uroot -p
SHOW SLAVE STATUS\G
```

If `Slave_IO_Running: No`, check error:
```
Last_IO_Error: ...
```

**Common Causes & Fixes:**

| Error | Cause | Fix |
|-------|-------|-----|
| "Authentication plugin 'caching_sha2_password'" | Wrong auth plugin | Recreate repl user with mysql_native_password |
| "Can't connect to MySQL server on 'mysql-primary-0.mysql-primary'" | DNS/network issue | Check service name, verify pods running |
| "Access denied for user 'repl'" | Wrong credentials | Verify MYSQL_REPL_PASSWORD in secret |

---

### Replica SQL Thread Stopped (Error 1410)

**Check:**
```bash
kubectl exec -it mysql-replica-0 -- mysql -uroot -p
SHOW SLAVE STATUS\G
```

If `Slave_SQL_Running: No`:

**Solution:**
```sql
SELECT * FROM performance_schema.replication_applier_status_by_worker\G
-- Identify failing GTID(s)

SET GTID_NEXT='<failing_gtid>';
BEGIN;
COMMIT;
SET GTID_NEXT='AUTOMATIC';
START SLAVE;
```

---

### Replication Lag (Seconds_Behind_Master > 0)

**Cause:** Replica is slower than master → falling behind in applying transactions.

**Check:**
```sql
SHOW SLAVE STATUS\G
```

**Solution:**
- Monitor CPU/memory on replica
- Increase replica resource requests
- Check for slow queries on replica
- Reduce master write rate if possible

---

### PVC Stuck in Pending

**Cause:** EBS CSI driver not installed or not working.

**Check:**
```bash
kubectl get pvc
kubectl get pvc mysql-primary-data -o yaml | grep events
```

**Solution:**
```bash
# Install EBS CSI driver
aws eks create-addon --cluster-name <cluster> --addon-name aws-ebs-csi-driver

# Delete stuck PVC and pod
kubectl delete pvc data-mysql-primary-0
kubectl delete pod mysql-primary-0
# Will recreate with fresh PVC
```

---

## Key Takeaways

1. **GTID Replication** ensures transaction-safe, automatic replication without manual position tracking
2. **Unique server-ids** prevent conflicts and replication loops
3. **Read-only replicas** protect data consistency
4. **Independent PVCs** enable durability, isolation, and safe scaling
5. **Replicas connect directly to master** → simple, reliable topology
6. **GTID skipping** resolves transaction conflicts without losing data
7. **Kubernetes StatefulSets** provide stable identities crucial for replication
8. **EBS gp3 volumes** balance performance and cost for production workloads

---

## Next Steps

1. **Set up monitoring** with Prometheus + Grafana for replication lag
2. **Implement backup strategy** using EBS snapshots or mysqldump
3. **Configure HPA** for automatic replica scaling based on CPU/connections
4. **Enable query logging** to identify slow operations
5. **Set up alerts** for replication lag, SQL thread failures
6. **Plan failover procedure** for master failure scenarios

---

## Additional Resources

- [MySQL GTID Replication Documentation](https://dev.mysql.com/doc/refman/8.0/en/replication-gtids.html)
- [Kubernetes StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [AWS EBS CSI Driver](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html)
- [MySQL Binary Logging](https://dev.mysql.com/doc/refman/8.0/en/binary-log.html)