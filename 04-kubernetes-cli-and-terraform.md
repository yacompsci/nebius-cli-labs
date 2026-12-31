# Create a Kubernetes cluster with CLI and Terraform

| Setup | Supplied |
|---|---|
| Access | Training profile, project ID, subnet ID and client IPv4 CIDR |
| Tools | Nebius CLI, `kubectl`, Terraform 1.13.4 or later, and `curl` |
| Cost | One managed cluster and one CPU worker at a time. [Nebius pricing](https://nebius.com/prices) |

## Task 1. Create a cluster using the CLI

### 1. Set the project and create the cluster

~~~bash
export PROFILE='<training-profile>'
export PROJECT_ID='<project-id>'
export SUBNET_ID='<subnet-id>'
export CLIENT_CIDR='<lab-client-ip/32>'

nebius --profile "$PROFILE" iam whoami

nebius --profile "$PROFILE" mk8s cluster create --parent-id "$PROJECT_ID" \
  --name cli-k8s --control-plane-version 1.35 --control-plane-subnet-id "$SUBNET_ID" \
  --control-plane-etcd-cluster-size 3 \
  --control-plane-endpoints-public-endpoint=true \
  --control-plane-endpoints-public-endpoint-allowed-cidrs "$CLIENT_CIDR"
~~~

~~~bash
nebius --profile "$PROFILE" mk8s cluster list --parent-id "$PROJECT_ID" --all
~~~

Find `cli-k8s` and copy its ID.

### 2. Add a worker and connect

~~~bash
export CLUSTER_ID='<cli-k8s-id>'

nebius --profile "$PROFILE" mk8s node-group create --parent-id "$CLUSTER_ID" \
  --name workers --fixed-node-count 1 \
  --template-resources-platform cpu-d3 --template-resources-preset 4vcpu-16gb \
  --template-boot-disk-type network_ssd --template-boot-disk-size-gibibytes 100 \
  --template-os ubuntu24.04
~~~

Copy the node group ID for cleanup. Fetch credentials into a lab-specific file and list the nodes.

~~~bash
nebius --profile "$PROFILE" mk8s cluster get-credentials \
  --id "$CLUSTER_ID" --external --kubeconfig ./cli-k8s.kubeconfig

kubectl --kubeconfig ./cli-k8s.kubeconfig get nodes
~~~

Wait until the worker shows `Ready`.

### 3. Write the Deployment manifest

Open `web.yaml` in your editor and paste this manifest.

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lab-web
spec:
  replicas: 1
  selector:
    matchLabels:
      app: lab-web
  template:
    metadata:
      labels:
        app: lab-web
    spec:
      containers:
        - name: nginx
          image: nginx:alpine
          ports:
            - containerPort: 80
          volumeMounts:
            - name: site-content
              mountPath: /usr/share/nginx/html
              readOnly: true
      volumes:
        - name: site-content
          configMap:
            name: site-content
~~~

### 4. Add the sample data and deploy

~~~bash
kubectl --kubeconfig ./cli-k8s.kubeconfig create configmap site-content \
  --from-literal='index.html=Release v1 from Kubernetes'

kubectl --kubeconfig ./cli-k8s.kubeconfig apply -f web.yaml
kubectl --kubeconfig ./cli-k8s.kubeconfig rollout status deployment/lab-web
~~~

Check that the Deployment rolls out successfully.

### 5. Read the result

~~~bash
kubectl --kubeconfig ./cli-k8s.kubeconfig port-forward deployment/lab-web 8080:80
~~~

Leave that command running. In a second terminal, request the page.

~~~bash
curl -fsS http://127.0.0.1:8080/
~~~

The response is `Release v1 from Kubernetes`.

### 6. Remove the workload and cluster

Stop port forwarding with Ctrl+C. Run these commands in the first terminal.

~~~bash
kubectl --kubeconfig ./cli-k8s.kubeconfig delete -f web.yaml
kubectl --kubeconfig ./cli-k8s.kubeconfig delete configmap site-content

nebius --profile "$PROFILE" mk8s node-group delete --id '<workers-node-group-id>'
nebius --profile "$PROFILE" mk8s cluster delete --id "$CLUSTER_ID"

nebius --profile "$PROFILE" mk8s cluster list --parent-id "$PROJECT_ID" --all
~~~

Check that `cli-k8s` is gone.

## Task 2. Create a cluster using Terraform

### 1. Create the four files

~~~bash
mkdir terraform-k8s
cd terraform-k8s
touch main.tf provider.tf terraform.tfvars variables.tf
~~~

### 2. Set the provider

Open `provider.tf` and paste the following.

~~~hcl
terraform {
  required_providers {
    nebius = {
      source  = "nebius/nebius"
      version = "= 0.6.61"
    }
  }
}

provider "nebius" {
  domain    = var.api_endpoint
  parent_id = var.project_id
}
~~~

### 3. Define the cluster and worker group

Open `main.tf` and paste the following.

~~~hcl
resource "nebius_mk8s_v1_cluster" "lab" {
  name      = "terraform-k8s"
  parent_id = var.project_id

  control_plane = {
    subnet_id         = var.subnet_id
    version           = "1.35"
    etcd_cluster_size = 3

    endpoints = {
      public_endpoint = {
        allowed_cidrs = [var.client_cidr]
      }
    }
  }
}

resource "nebius_mk8s_v1_node_group" "workers" {
  name             = "workers"
  parent_id        = nebius_mk8s_v1_cluster.lab.id
  fixed_node_count = 1

  template = {
    resources = {
      platform = "cpu-d3"
      preset   = "4vcpu-16gb"
    }
    boot_disk = {
      type           = "NETWORK_SSD"
      size_gibibytes = 100
    }
    os = "ubuntu24.04"
  }
}

output "cluster_id" {
  value = nebius_mk8s_v1_cluster.lab.id
}
~~~

### 4. Declare the variables

Open `variables.tf` and paste the following.

~~~hcl
variable "api_endpoint" {
  type = string
}

variable "project_id" {
  type = string
}

variable "subnet_id" {
  type = string
}

variable "client_cidr" {
  type = string
}
~~~

### 5. Set the values

Open `terraform.tfvars`. Use the same project, subnet and client CIDR as in Task 1.

~~~hcl
api_endpoint = "api.nebius.cloud"
project_id   = "<project-id>"
subnet_id    = "<subnet-id>"
client_cidr  = "<lab-client-ip/32>"
~~~

### 6. Initialize, plan and apply

~~~bash
export NEBIUS_IAM_TOKEN=$(nebius --profile "$PROFILE" iam get-access-token)

terraform init
terraform plan
~~~

Check that the plan adds two resources.

~~~bash
terraform apply
~~~

Review the plan again. Type `yes` when the two resources match the plan you inspected.

### 7. Verify and destroy

~~~bash
terraform output cluster_id
nebius --profile "$PROFILE" mk8s cluster list --parent-id "$PROJECT_ID" --all
nebius --profile "$PROFILE" mk8s node-group list --parent-id '<terraform-cluster-id>' --all
~~~

Find `terraform-k8s` and its `workers` node group.

~~~bash
terraform destroy -auto-approve
terraform state list
nebius --profile "$PROFILE" mk8s cluster list --parent-id "$PROJECT_ID" --all
unset NEBIUS_IAM_TOKEN
~~~

Terraform state is empty and `terraform-k8s` is gone.
