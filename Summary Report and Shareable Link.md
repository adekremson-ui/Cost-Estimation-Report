# Azure Cost Estimation Summary

EdTech platform for approximately 5000 students • East US • Cost-conscious, scalable Azure design.

## Design rationale

My approach was to use managed services that meet the platform’s current needs without introducing unnecessary operational overhead. Although the platform serves 5,000 students, its application is relatively straightforward; I prioritized simplicity, resilience and predictable baseline costs, while leaving scope to grow.

Compute: Azure App Service (Linux, Premium V3 P1V3, two instances). I chose App Service over AKS because the application does not currently justify the complexity of cluster management, node sizing, Kubernetes operations and additional monitoring. App Service offers managed hosting, deployment support and horizontal scaling. Two instances provide baseline capacity and reduce reliance on a single application instance; the one-year reservation helps control steady-state cost.

Data: Azure SQL Database (General Purpose, 4 vCores, 32 GB). Student profiles, courses, enrolments and submissions are naturally relational and benefit from SQL queries and transactional consistency. Azure SQL is therefore a more direct, lower-complexity fit than Cosmos DB, whose distributed NoSQL capabilities are not currently required. Zone redundancy and the estimated standby disaster-recovery replica strengthen resilience; the one-year reservation addresses predictable database usage.

Content: Blob Storage (GPv2, Hot, LRS) and Azure CDN. I separated documents and media from the relational database to avoid expensive database storage. The estimate allows 3 TB of hot blob storage for frequently accessed educational content and submissions, with 1 TB of CDN delivery to reduce repeated origin requests and improve content access during busy periods. LRS keeps storage costs down, though it does not provide region-level disaster recovery.

## Security, operations and connectivity

Microsoft Entra ID Premium P1 supports stronger access controls, while the estimate also includes one P2 licence. For monitoring, I selected Azure Monitor with a planning assumption of 100 GB of Log Analytics data ingestion per month which is equivalent to 3.33GB per day * 30days to provide application and infrastructure visibility, support troubleshooting and inform alerts.

Virtual Network and Azure DNS support connectivity and name resolution; the unused Virtual Network Manager line adds no cost. A $100/month support allowance is included.

## Seasonal demand and cost management

Demand will rise during exam preparation, assignment deadlines and results publication. I therefore chose a two-instance App Service baseline and a managed platform that can scale out when CPU, memory or request metrics justify it, then scale back after the peak. Autoscale rules still need to be configured; the estimate is not itself proof of autoscaling.

CDN caching should absorb repeated downloads, while SQL performance and connection usage should be monitored to determine whether temporary database scaling is needed. Reservations suit stable baseline usage, not all peak capacity.

## Operational considerations

I would review Log Analytics ingestion volumes against the 100 GB/month planning allowance and tune data collection to retain useful diagnostics without unnecessary spend.

I would also validate the need for additional identity licensing, SQL retention and disaster-recovery coverage as requirements develop, while reviewing autoscaling thresholds and costs ahead of each examination period.

Shareable link: https://azure.com/e/da410bf955f74fa792fa8c7037d5d182
