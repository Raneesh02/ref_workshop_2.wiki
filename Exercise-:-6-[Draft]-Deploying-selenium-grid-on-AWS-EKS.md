# Deploying a Kubernetes Cluster in EKS using AWS CloudShell and Helm

This guide provides step-by-step instructions to create a Kubernetes cluster in Amazon EKS using AWS CloudShell and then deploy Selenium Grid using Helm.

## Prerequisites

Before proceeding, ensure you have the following:

- An AWS account with necessary permissions to create EKS clusters.
- AWS CloudShell access.
- Helm installed and configured in AWS CloudShell.
- AWS CLI configured with appropriate IAM credentials.

## Step 1: Set Up AWS CloudShell

1. **Access AWS CloudShell**: 
   - Navigate to the AWS Management Console.
   - In the search bar, type **CloudShell** and select the service.
   - AWS CloudShell will open in a new browser window.

2. **Install AWS CLI**:
   - AWS CloudShell comes with the AWS CLI pre-installed. You can check the version using:
     ```bash
     aws --version
     ```

## Step 2: Create an EKS Cluster

1. **Create an EKS Cluster**:
   - Run the following command to create an EKS cluster. Replace `<cluster-name>` and `<region>` with your desired values:
     ```bash
     aws eks create-cluster \
       --name <cluster-name> \
       --region <region> \
       --kubernetes-version 1.24 \
       --role-arn <role-arn> \
       --resources-vpc-config subnetIds=<subnet-ids>,securityGroupIds=<security-group-ids>
     ```

2. **Create Node Group**:
   - Create a node group associated with your cluster:
     ```bash
     aws eks create-nodegroup \
       --cluster-name <cluster-name> \
       --nodegroup-name <nodegroup-name> \
       --subnets <subnet-ids> \
       --instance-types t3.medium \
       --scaling-config minSize=1,maxSize=3,desiredSize=2 \
       --ami-type AL2_x86_64 \
       --node-role <node-role-arn>
     ```

3. **Update kubeconfig**:
   - Once the cluster is created, update your kubeconfig to interact with the cluster:
     ```bash
     aws eks update-kubeconfig --region <region> --name <cluster-name>
     ```

## Step 3: Install Helm in AWS CloudShell

1. **Install Helm**:
   - If Helm is not already installed in your CloudShell environment, install it with:
     ```bash
     curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash
     ```

2. **Add Helm Repository**:
   - Add the official Selenium Helm chart repository:
     ```bash
     helm repo add selenium https://charts.selenium.dev
     helm repo update
     ```

## Step 4: Deploy Selenium Grid using Helm

1. **Create Namespace**:
   - It is recommended to create a namespace for your Selenium Grid deployment:
     ```bash
     kubectl create namespace selenium-grid
     ```

2. **Deploy Selenium Grid**:
   - Deploy Selenium Grid using Helm:
     ```bash
     helm install selenium-grid selenium/selenium-grid --namespace selenium-grid
     ```

## Conclusion

By following these steps, you have successfully created an EKS cluster using AWS CloudShell and deployed Selenium Grid using Helm. You can now proceed to scale your grid or run tests against it as needed.
