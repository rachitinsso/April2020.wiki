* IPv4 : 32 bit field
* IPv6 : 128 bits

Step - 1: Goto Route53 and register a domain.

Routing Policies : 
1) Simple Routing - Random Order
route53 -> create record set -> Type A- IPv4 address and add IP address of each server and create

2) Weighted Routing
You will be assigning weight to different servers and route 53 will route traffic accordingly

Health Check : 
You can set health checks on individual record sets.
If a record set fails a health check it will be removed from Route 53 until it passes the health check.
You can set SNS notifications to alert you if a health check is failed.

3) Latency-based Routing
Routing will be based on latency with respect to user.

4) Failover Routing
This is used when you want to create an active/passive set up. Route 53 will monitor the health of your primary site using a health check.

5) Geolocation Routing
based on geolocations your traffic will be sent. It can be based on your continents or countries.

6) Geoproximity Routing
based on geolocation of your user and resource. this is based on traffic flow. you need to create a traffic policy.
co-ordinates, x and y axis

7) Multivalue Answer Routing
it is simple routing + health check up
 