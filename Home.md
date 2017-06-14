# Introduction
This wiki describes briefly how to compile and test the service registration-service. It implements a RESTful web service that accepts HTTP GET and HTTP POST requests.

* HTTP GET request: It queries customer details from the DB.
* HTTP POST request: It registers a new customer into the DB.

The Web Service uses basic authentication, and in production environment has also TLS security using Apache HTTP server as a proxy.

# Development
It is possible to compile it with maven or gradle, but this wiki focuses only in gradle.
### Build the service
`$ gradle build`

### Create files for eclipse
`$ gradle eclipse`

### Execute the JUnit tests
The JUnit tests run with the following command.

`$ gradle test`

# E2E Testing
### Test environment
The following command sends a HTTP GET request to Spring Actuator to check the status of the service.

`curl -u user:password -X GET https://localhost:9001/health`

The service initially creates a customer entry into the DB, we can request its details with the following HTTP GET request.

`curl -u user:password -X GET https://localhost:9001/registration?id=1`

We can use a HTTP POST to register a new customer into the DB. We first create the file postExample.json to define the new customer.

`{"customerId":"NSW3","customerName":"ThirdOne","contactPerson":"someone please","email":"myemail@gmail.com","phoneNumber":"+61423123456"}`

and now we send the HTTP POST request using the created file postExample.json.

`curl -u user:password -H "Accept: application/json" -H "Content-Type: application/json" -X POST https://52.63.116.246:443/registration -d @postExample.json`

Check the customer that has just been created into the DB.

`curl -u user:password -X GET https://localhost:9001/registration?id=2`


### Production environment
In production environmnet we need to use the curl option "--insecure" in order to accept the self-signed certificate, and use the correct production ip and port.

Check the Spring Actuator health service.

`curl --insecure -u user:password -X GET https://52.63.116.246:443/health`

Check the example customer initially inserted into the DB.

`curl --insecure -u user:password -X GET https://52.63.116.246:443/registration?id=1`

Register a new customer.

`curl --insecure -u user:password -H "Accept: application/json" -H "Content-Type: application/json" -X POST https://52.63.116.246:443/registration -d @postExample.json`