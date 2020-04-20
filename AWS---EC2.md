## EC2 - Elastic Compute Cloud

* You are able to provision virtual machine in the cloud in just minutes.
### EC2 Pricing Model : 
* On Demand : Allows you to pay a fixed rate by hour (or by the second) with no commitment.
* Reserved : Capacity Reserved. Contract 1yr to 3yr. Low Cost
1. Standard Reserved Instances
2. Convertible Reserved Instances
3. Scheduled Reserved Instances

* Spot : Enables you to bid whatever price.
* Dedicated Hosts : It allows you to use your existing server-bound software licenses. Compliance and No-Multi tenancy.

### Security Group (Stateful) : 
* All inbound traffic is blocked by default.
* Changes to SG is immediately
* You can block specific port or individual IP address using security group.
* You can attach more than one SG to EC2 instance.
* You can allow rules, but can't config deny rules.

## EBS

Elastic Block Store - Virtual Harddisk. 

1. General Purpose (SSD) - IOPS 16000 - work loads
2. Provisioned IOPS(SSD) - 64000 - database
3. Throughput optimised HDD - 500 - Bigdata
4. Cold HDD - 250 - File Servers
5. EBS Magnetic - 40-200 - workload where data is infrequently accessed



