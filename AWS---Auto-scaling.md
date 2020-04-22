* Auto Scaling has 3 components :
1. Groups : Logical components like Application/Webserver Group/Database group
2. Configuration Templates : Group uses template to launch EC2 instance.
3. Scaling Options : You can specify when to scale i.e. on specific time or specified condition.

* Scaling Options : 
1. Maintain current instance level all time. - periodic health check and launch ec2 instance.
2. Scaling manually.
3. Scale based on schedule.
4. Scale on demand - CPU utilization 
5. Use predictive scaling - EC2 auto scaling using AWS auto scaling. Predicting based on the previous performance.

EC2 -> Auto Scaling -> Launch configuration -> Bootstrap script