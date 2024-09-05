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

## Congratulations now you have been able to use Github Actions, Kubernetes, Helm Charts, AWS EKS, Selenium-Grid to run your test cases on the cloud  
