Amazon VPC (Virtual Private Cloud) : It lets you provision logically isolated section of AWS where you can launch AWS resources in a virtual network that you define. Virtual Private Data Center.

Complete control 👍
1. Your IP address range.
2. Creation of subnets.
3. Configuration of route tables.
4. Network gateways.

For Example : You can create a public-facing subnet for webservers that has access to internet and place your backend systems like databases in private-facing subnet with no internet access.

you can leverage multiple layers of security using Security Groups and Network Access Control Lists, to help control access to Amazon EC2 instances in each subnet.

You can create a Hardware VPN  connection between your corporate data center and your VPC and leverage the AWS as an extension of your corporate Datacenter.

Architecture of VPC 👍 
1. Region is having VPC.
2. Two ways to enter Internet Gateway and Virtual Private Gateway.
3. Router routes to Route Table.
4. Then it goes to Network ACL which is very much like a firewall. These are stateless and can allow or deny rules. It can block specific IP addresses.(ACL- Access Control List)
5. Then we go to Security Group which is statefull. 

Public Subnet EC2 is accessible over internet. Private Subnet is only accessed via Public Subnet EC2 SSH.

Private IP Address :
10.0.0.0 - 10.255.255.255
172.16.0.0 - 172.31.255.255
192.168.0.0 - 192.168.255.255 

What can we do with a VPC?
1) Launch instances into a subnet of your choosing
2) Assign custom IP address ranges in each subnet
3) Configure route tables between subnets
4) Create internet gateways and attach it to our VPCs
5) Better Security control over AWS resources.
6) Instance Security Groups
7) Subnet network ACL

## Default VPC : 
1. User friendly, allows you to immidiately deploy instances.
2. All subnet of VPC have route out to internet. (accessible to internet)
3. Each EC2 instace has both public and private IP address.
## VPC Peering : 
One VPC can connect to other via direct network route using private IP address.

## Custom VPC : 
By Default,
1) Security Group - to open port like 80, 443. Only do for inbound and dont worry about outbound
2) Network ACL
3) Route Table
4) Router

chmod 400 mykp.pem

It won't create any subnets, nor will it create a default internet gateway.
You can only have 1 internet Gateway per VPC
Security Groups can't span VPCs.

SSH abc@ipaddress -i mykp.pem

# NAT Instance & NAT Gateways 
----------------------------------
For a EC2 instance in private SubNet to connect to internet.

NAT Instance : It is a EC2 instance

EC2 -> community AMI -> NAT -> Network (custom VPC) -> public SN -> security group -> launch EC2

You must disable source/destination check on this instance. EC2 by default checks to be the source/destination.

Now, create a route, for custom VPC, we need to alter the route table. add 0.0.0.0/0 for internet and target should be our net instance.

This architecture is not suitable for a large number of private subnet EC2 instances. This NAT Instance would be a single point of failure.

NAT Gateway : It is a high available Gateway for private SN to connect to internet without becoming public.

VPC Dashboard -> Net Gateway -> Choose Subnet as public subnet -> Create New Elastic IP 

Edit Root Table : Add 0.0.0.0/0 and TARGET as NAT Gateway.

You should not create a NAT gateway in one AZ to make it single point of failure. Instead, you should make it available in each AZ. you should ensure routing to the NAT gateway in the same AZ.

# Network ACL :
*  Whenever we create NACL it by default deny everything.
*  Then, we need to allow inbound and outbound access rules.
*  Stateless, Inbound and Outbound.
* Rules are executed in chronological order. If you wanna add Deny rule it should be before Allow rule.

* VPC automatically comes with default network ACL, and by default it allows all outbound and inbound traffic.

* Each subnet in your VPC must be associated with a network ACL. if you dont explicitly associate a subnet with a NACL, * * the subnet is automatically associated with default network ACL.

* Block IP address using ACL and not security groups.
* ACL can associate with multiple subnet. but, subnet can associate with only one ACL.
* They are stateless; responses to inbound traffic are subject to the rules for outbound traffic. (Vice Versa)

-------------------------
# ELB & VPC: 
## Application LB
When you are provisioning a load balancer. You will need atleast two public subnets.

## Network LB
## Classic LB
 
--------------------------------
#VPC Flow Logs
It captures IP traffic going to and from network interface in your VPC. It is stored in using Amazon CLoudWatch logs.

-------------------------------
#Bastions
Bastions is used to securely administer EC2 instances (Using SSH or RDP).
You cannot use NAT gateway as Bastion Host.
--------------------------------

# Direct Connect 
Direct Connect directly connects your data center to AWS

---------------------------------
# What is A VPC Endpoint?
A VPC endpoint enables you to privately connect your VPC to supported AWS services and VPC endpoint services powered by PrivateLink without requiring an internet gateway, NAT device, VPN connection, or AWS Direct Connect connection.

2 types : 
Interface endpoint : Elastic network interface with private IP address that serves as an entry point for traffic destined to supported services.

Gateway : looks like a NAT gateway

-------------------------------
HA VPN
You can create high availability using Autoscaling Groups, multiple subnets in different AZs, and a script to automate failover.

-----------------------------------
VPC Peering : https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html

A VPC Peering connection is the connection between two VPCs using Private IPv4 or IPv6. They share resources as if they are on the same network. VPC peering utilizes Amazon backbone network and not dependent on internet. This way it is protected from exploits like DDoS attacks.



