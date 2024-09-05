## Prerequisites

- AWS EKS Selenium Grid is up and running
- Local execution was success
- Github Action is enabled

## Step 1 : Create a new git branch and Change Driver initialisation to user remotewebdriver 

```
            threadLocalDriver.set(new RemoteWebDriver(new URL("http://<amazon_url>:4444"),chromeOptions)); //replace the amazon_url with your grid url
```

## Step 2 : Push the changes and create a new PR

 Notice for the pr raised the Github actions should run with taking the new grid url and able to do our execution and provide us the results.

:dizzy: :boom:

## Congratulations now you have been able to use 
* Github Actions : To Start the trigger for test cases
* Selenium-Grid : To allow handling of multiple requests and session from tests to allow parallel runs
* Docker and Docker Compose : To understand containers and their working to deploy selenium grid as hub and node for local debugging
* Kubernetes : to handle different configs, containers , nodes to make sure selenium-grid is deployed with nodes running properly
* Helm Charts : to deploy applications in kubernetes cluster with ease 
* AWS EKS : To start kubernetes cluster on the cloud and deploy selenium-grid 
* AWS CloudShell : to get terminal access for aws resources

