* IAM allows you to manage users and their level of access to AWS console.

Identity Access Management (IAM) offers the following :
1) Centralized control of your AWS account.
2) Shared Access to your AWS account.
3) Granular Permissions
4) Identity Federation (including Active Directory, Facebook, LinkedIn etc.)
5) Multifactor Authentication
6) Provide temporary access for users/devices and services where necessary.
7) Allows you to setup your own password rotation policy.
8) Integrates with many different AWS services.
9) Supports PCI DSS Compliance.

# Key terminology for IAM
1) Users : End users such as people, employees of an organization etc.
2) Groups : A collection of users. Each user in the group will inherit the permissions of the group.
3) Policies : Policies are made up of documents, called policy documents. These documents are in a format called JSON and they give permissions as to what a User/ Group / Role is able to do.
4) Roles: You create roles and and assign them to AWS Resources.

# Welcome to Identity and Access Management :
1) IAM users sign-in link ( you can customize it and share with users)
2) First Step to secure your root account with multifactor authentication (MFA).
3) Create User -> Assign it to the group -> group is attached to a policy

Policy (Administrator Access):
{
  "Version":"2012-10-17",
  "Statement" : [
{
"Effect":"Allow",
"Action":"*",
"Resource":"*"
}
]
}

4) Manage Password Policy : Password length, required at least one upper case etc.

5) Role : A role is created for a service like EC2, Lambda to give access to another service by leveraging policy.

-------------------
#Billing Alarm : Cloud Watch -> Alarms -> Create Alarms
Specify Metric and Conditions

Create a topic using SNS (Simple Notification Service)
and then furnish your email, get email and subscribe to that topic.

--------------------
# Auto Scaling
# What is Scalability?
Scalability is the capacity for an architecture to grow vertically (increasing the power of the machines) or horizontally (adding new machines) depending on the parameter

AWS has an auto-scaling service that automatically resizes your instance clusters. You set the minimum and maximum number of your instance pool. The machines will start and stop automatically according to your needs and within your limits.

# What is Resilience ?
Resilience is the ability of an architecture to continue providing the same quality of service even if some of its resources become inaccessible. For example, if one of your web servers falls over, the website continues to work properly.

AWS has several choices that provide your architectures resilience, such as the RDS Multi-AZ deployment that allows you to have multiple databases with different datacenters, so if a datacenter with your database fails, the other replications take over. You can also do this with your web servers and ELB service to redirect your traffic only to the operational servers.

https://www.artifakt.io/blog/2018/01/news/cto-advice-scalability-resilience-with-aws-7599

# Amazon CloudFront
Amazon CloudFront is a fast content delivery network (CDN) service that securely delivers data, videos, applications, and APIs to customers globally with low latency, high transfer speeds, all within a developer-friendly environment.

https://jayendrapatil.com/aws-high-availability-fault-tolerance-architecture-certification/

# Read this compulsary : https://cloud.netapp.com/blog/understanding-aws-high-availability-compute-sql-and-storage 