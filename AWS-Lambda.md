### AWS Lambda

* It is a compute service where you can upload your code and create a lambda function. AWS lambda takes care of provisioning and managing the servers that you use to run code. You don't have to worry about OS, patching, scaling etc.

* You could use lambda in following ways 
1. Event driven service : AWS lambda runs your code in response to events like change in S3 or Dynamo DB.
2. Compute Service : To run your code in response to HTTP request using Amazon API Gateway or API calls made using Amazon SDK.
   API Gateway will proxy the request for Lambda.

### How is Lambda Priced?
* Number of Requests
  1 million is free. $0.20 per 1 million requests
* Duration
  $0.00001667 for every GB-second used.

### Lambda Cool
* Cheap
* Scalable
* No Servers

### Create Lambda : 
1. Give Runtime
2. Create Role and config policy as "Simple Microservice"
3. Config Triggers for ex API Gateway