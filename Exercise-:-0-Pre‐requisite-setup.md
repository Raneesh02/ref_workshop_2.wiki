# Pre-requisite Setup for QA Infrastructure Workshop

## Step 1: Clone the Repository

1. Ensure you have Git installed by running the following command:
`git --version`

You should see the Git version in the output.

2. Clone the workshop repository using the following command:
git clone <repository_url>
Replace `<repository_url>` with the actual URL of the repository. This will create a local copy of the repository on your machine.

---

## Step 2: Install Docker

1. Docker needs to be installed and working 

Install docker https://www.docker.com/products/docker-desktop/ 

For virtualisation issues : https://support.hp.com/in-en/document/ish_5637142-5637191-16 


2. After installation, verify Docker is installed correctly by running:
`docker --version`

You should see the Docker version in the output.

---
## Step 3: Enable Kubernetes for docker desktop

1. **Open Docker Desktop:**
   - Launch Docker Desktop from your applications.

2. **Enable Kubernetes:**
   - Click on the Docker Desktop icon in your system tray.
   - Navigate to the **Settings** or **Preferences** menu.
   - Select the **Kubernetes** tab from the left sidebar.
   - Check the box that says **Enable Kubernetes**.
   - Click **Apply & Restart** to start Kubernetes.

3. **Verify Kubernetes is Running:**
   - Open a terminal and run the following command to check the status of Kubernetes:
     ```bash
     kubectl cluster-info
     ```
   - If Kubernetes is running correctly, you should see output similar to:
     ```
     Kubernetes control plane is running at https://localhost:6443
     CoreDNS is running at https://localhost:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
     ```

4. **Check Nodes Status:**
   - Ensure that your Kubernetes node is ready by running:
     ```bash
     kubectl get nodes
     ```
   - You should see something like:
     ```
     NAME             STATUS   ROLES           AGE   VERSION
     docker-desktop   Ready    control-plane   10m   v1.25.4
     ```

---

## Step 4: Working AWS Account with Access Keys

1. Ensure you have an active AWS account. If you don’t have one, sign up at:  
[https://aws.amazon.com](https://aws.amazon.com)

2. Generate AWS access keys by following the instructions:  
[https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html)



