# Task A & B Repos
https://github.com/edwardlawzy/obelion-terraform

https://github.com/edwardlawzy/obelion-backend

https://github.com/edwardlawzy/obelion-frontend

# Task C: Cloud Migration Strategy (AWS to Azure)

### Objective
This is a plan for migrating the entire AWS infrastructure (EC2, RDS, S3) and application assets to a new Azure environment. The priority is maintaining data integrity while avoiding downtime and achieving the migration within the smallest timeframe.

### Strategy: Parallel Infrastructure & Replication Cutover

We will execute a lift and shift strategy. The new Azure environment will be built and tested simultaneously with the existing AWS production environment. Downtime will be for a brief moment to finalize database synchronization to avoid data corruption.



---

## Phase 1: Azure Infrastructure

1.  **IaaC Conversion:** The existing AWS Terraform script will be rewritten to use the AzureRM provider.
    * AWS VPC ---> Azure Virtual Network
    * AWS EC2 ---> Azure Virtual Machines (Ubuntu 22.04)
    * AWS RDS MySQL ---> Azure Database for MySQL
2.  **Network:** We need to replicate the network access restrictions. We will convert all the Security Groups in AWS to Azure Network Security Groups to maintain the same level of network security.
3.  **Assets:** We need to confirm the location of all static assets (product images, PDFs). If they are on the an EC2 or S3, they will be migrated to Azure Blob Storage and as for RDS database, it will be replicated to Azure Database for MySQL.
4.  **CI/CD:** The existing GitHub Actions will need to be updated. The deployment scripts will remain the same but the secrets for the VM IPs and SSH keys must be replaced with the new Azure VM credentials.

---

## Phase 2: Parallel Deployment and Data Synchronization

1.  **Infrastructure Provisioning:** We will apply the Azure Terraform script to deploy the Frontend and Backend VMs and the Azure MySQL Server. We'll launch template equivalent in Terraform to immediately install necessary packages (PHP, Composer, Docker) on the new VMs. (Or we can convert the launch template to ansible playbook and use ansible instead)
2.  **Database Replication Setup:** We can use MySQL's native binary log replication
    * The AWS RDS instance will be configured as the Primary
    * The Azure MySQL Server will be configured as the Replica
    * A temporary network rule will be created to allow replication traffic between the clouds until synchronization is complete.
(We can also use MySQL dump to migrate the database but to perform the dump we need to stop all services for a longer time)

3.  **Asset Migration:** We'll use tools like AzCopy or rsync to bulk-transfer the application assets from S3 or EC2 into the new Azure Blob Storage.

---

## Phase 3: The Minimal-Downtime Cutover

1.  **Stop All Services:** We must start by stopping all services. This is the critical to stops all incoming write operations to the AWS database. This is to avoid data corruption.
2.  **Synchronization:** We monitor the MySQL replication. Once the replication finishes, we are certain the Azure database holds all the data the AWS database does.
3.  **Shifting:** We break the replication link and immediately Set the Azure MySQL Server from a replica to a standalone primary server.
4.  **Configuration:** We update the Laravel environment file (.env) to replace the old AWS RDS endpoint with the new Azure MySQL connection string.

---

## Post-Migration and Optimization

* **Monitoring:** The new environment is put under observation using Azure Monitor. The CPU utilization alert is replicated in Azure Monitor, sending notifications via email using an Azure Action Group.
* **Decommissioning:** After a stable period with zero issues the old AWS infrastructure is deleted to stop billing.
* **Recommendation:** For future scalability, the architecture should be moved towards using Kubernetes and Application Load Balancers for traffic management.
