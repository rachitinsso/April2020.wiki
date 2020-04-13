Amazon VPC (Virtual Private Cloud) : It lets you provision logically isolated section of AWS where you can launch AWS resources in a virtual network that you define.

Complete control 👍
1. Your IP address range.
2. Creation of subnets.
3. Configuration of route tables.
4. Network gateways.

For Example : You can create a public-facing subnet for webservers that has access to internet and place your backend systems like databases in private-facing subnet with no internet access.

you can leverage multiple layers of security using Security Groups and Network Access Control Lists, to help control access to Amazon EC2 instances in each subnet.

You can create a Hardware VPN  connection between your corporate data center and your VPC and leverage the AWS as an extension of your corporate Datacenter.

Architecture of VPC 👍 
1. AZ is having VPC.
2. Two ways to enter Internet Gateway and Virtual Private Gateway.
3. Router routes to Route Table.
4. Then it goes to Network ACL which is very much like a firewall. These are stateless and can allow or deny rules. It can block specific IP addresses.(ACL- Access Control List)
5. Then we go to Security Group which is statefull. 

Public Subnet EC2 is accessible over internet. Private Subnet is only accessed via Public Subnet EC2 SSH.




