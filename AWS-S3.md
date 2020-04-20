S3 : It is object storage. It allows you to upload file and stored in Buckets.

* Universal Namespace.
* if file upload is successful then it gives Http 200 code.
* S3 is object based and it consists of : 
  a) Key - Name of object
  b) Value
  c) Version ID (Important for Versioning)
  d) Metadata
  e) Sub resource
     Access contol list
     torrent

How does consistency work for S3?
* Read after Write consistency for PUTS of new objects. (You are able to read immediately)
* Eventual consistency for overwriting PUTS and DELETES. (Can take sometime to propagate)

Availability : 99.9% avail
Durability : 99.11*9s

S3 Storage Classes : 

### 1. S3 Standard: 
* 99.99% availability and 99.11 9s % durability
* Stored redundantly across multiple devices in multiple facilities
* It is designed to sustain the loss of 2 facilities concurrently

### 2. S3 - IA (Infrequently Accessed) : 
1) IA but requires rapid access when needed.
2) Lower fee than S3, but you are charged a retrieval fee.

### 3. S3 One Zone - IA : 
1) Low cost option for IA data but do not require multiple AZ data resilience.

### 4. S3 - Intelligent Tiering
1) Optimize costs by automatically moving data to the most cost-effective access tier based on ML.

### 5. S3 Glacier
Secure, durable, and low-cost storage class for data archiving. Retrieval times configurable from minutes to hours.

### 6. S3 Glacier Deep Archive
Lowest cost storage class where a retrieval time of 12 hours is acceptable.

## You are charged for S3 in the following ways :
1. Storage
2. Requests
3. Storage Management Pricing
4. Data Transfer Pricing
5. Transfer Acceleration : It takes advantage of Amazon CloudFront's globally distributed edge locations.As the data arrives at the edge location, data is routed to Amazon S3 over optimized network path.
6. Cross Region Replication

* Control access to buckets using either a bucket ACL or using bucket policies.

## S3 Pricing Tiers :


## Lifecycle Mgmt :

* Lifecycle rule -> Storage class transition

Current Version -> Transition to Standard-IA after 30 days
                -> Transition to Amazon Glacier after 60 days


Previous Version -> Transition to Standard-IA after 30 days
                -> Transition to Amazon Glacier after 60 days 
                
* Object Expiration
Current Version and Previous Version

### Cross-Region Replication

You have to set replication rule.