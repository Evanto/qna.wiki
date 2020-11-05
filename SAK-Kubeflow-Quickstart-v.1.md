# Swiss Army Kube for Kubeflow: an open-source tool for easy setup and deployment of AWS EKS Kubeflow Kubernetes clusters with Terraform

[![Join us on Slack](https://img.shields.io/badge/%20-Join%20us%20on%20Slack-blue?style=for-the-badge&logo=slack&labelColor=5c5c5c)](https://join.slack.com/t/swiss-army-kube/shared_invite/)

<!-- Swiss-Army-Kube-Kubeflow_README -->
**[README](./README.md)** • **[Provectus](https://provectus.com/)**

## Overview

SAK Kubeflow is a free IaC tool for easy setup and deployment of AWS EKS Kubernetes clusters pre-configured with Kubeflow to help you quickly bring your ML to production. With SAK Kubeflow you get your production-ready Kubeflow cluster up and running on AWS in just a fraction of time it normally takes. In the process you also create a GitOps workflow.   

SAK Kubeflow uses Terraform for cluster configuration and deployment, ArgoCD to manage all Kubernetes resources (including ArgoCD itself), and Cognito to manage user authentication with user pools. 

Kubeflow SAK repository is a template of a cluster structure for your projects. Modify the .tfvars template to set up your cluster, deploy it on AWS with a couple of Terraform commands, and manage with ArgoCD UI/CLI. This simple yet powerful workflow allows you to configure and provision multiple dedicated ML-ready Kubeflow Kubernetes clusters (with different settings of variables, networks, Kubernetes versions, etc.) in no time. 

SAK Kubeflow is based on the main [Swiss-Army-Kube](https://github.com/provectus/swiss-army-kube) repository and is it's modification for the Kubeflow setup based on SAK's collection of modules. 

## Quickstart Contents

1. [Prerequisites](#prerequisites)
    + [AWS Account](#awsacc)
    + [IAM User](#iamuser)
    + [AWS CLI](#awscli) 
    + [Terraform ](#terraform) 
2. [Cluster Configuration](#clusterconfig)
3. [Cluster Deployment](#clusterserve)
4. [Cluster Access and Management](#clusteraccess)


## 1. Prerequisites

   + Fork and clone this repository
   + Install Terraform
   + Install AWS CLI

### 1.1 AWS Account

You should have and Amazon AWS account and a configured IAM user. If you don't have that yet, please use these guides: 
Setting up Amazon account
Creating and configuring IAM user

### 1.2 Install AWS CLI

Install AWS CLI using this [official guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html). 


### Install Terrafrom

Install Terraform using this [official guide](https://learn.hashicorp.com/tutorials/terraform/install-cli).

## 2. Set Up Your Cluster with Configuration Files 

To set up your cluster, modify these two configuration files as you need: 

- `backend.hcl`
- `terraform.tfvars`

### 2.1 Configure `backend.hcl`

Example configuration: 

``` hcl
bucket         = "bucket-with-terraform-states"
key            = "some-key/kubeflow-sandbox"
region         = "region-where-bucket-placed"
dynamodb_table = "dynamodb-table-for-locks"
```

This is a backend configuration file that stores Terraform state. 

### 2.2. Configure `terraform.tfvars`

Exaple configuration: 

``` hcl
# Main route53 zone id if exist.
mainzoneid = "id-of-route53-zone"

# Name of domains aimed for endpoints
domains = ["sandbox.some.domain.local"]

# ARNs of users who will have admin permissions.
admin_arns = [
  {
    userarn  = "arn:aws:iam::<aws-account-id>:user/<username>"
    username = "<username>"
    groups   = ["system:masters"]
  }
]

# Email that would be used for LetsEncrypt notifications
cert_manager_email = "info@some.domain.local"

# An optional list of users for Cognito Pool
cognito_users = [
  {
    email    = "qa@some.domain.local"
    username = "qa"
    group    = "masters"
  },
  {
    email    = "developer@some.domain.local"
    username = "developer"
  }
]
```

In most cases, you'll also need to override variables related to the GitHub repository (such as `repository`, `branch`, `owner`) in the `terraform.tfvars` file.


## 3. Deploy Your Kubeflow Kubernetes Cluster to AWS 

Deploy your configured cluster with the next three terraform commands. 

Initialize Terraform with the backend file (this command will download all remote dependencies): 

``` bash
terraform init --backend-config backend.hcl
```

Create the cluster (this command will create all required AWS resources like IAM roles, ASGs, S# buckets, a clean EKS): 
 
``` bash
terraform apply
```
 
To access your newly created EKS cluster in the current context and start using it, update your local kubefconfig file:

``` bash 
aws --region <region> eks update-kubeconfig --name <cluster-name>
```

After that you can manage your Kubernetes cluster with either ArgoCD CLI/UI or `kubectl` (install and configure it to manage cluster with `kubectl` commands).


## 4. Cluster Access and Management 

### 4.1 Preparing to use your cluster

Terraform commands will generate a few files in the default `apps` folder of the repository. You need to commit them in Git and push to your Github repository to start deploying services to your EKS Kubernetes cluster. 

Note that ArgoCD is pre-configured to listen to the current repository. When new changes come to the `apps` folder, it triggers the synchronization process and all objects placed in that folder get created.


### 4.2 Accessing Kubeflow and ArgoCD

By default, two endpoints for accessing services will be created:
- ArgoCD   `https://argocd.some.domain.local`
- Kubeflow `https://kubeflow.some.domain.local`

To access these URLs, configure Cognito User Pool with the name that matches your cluster name.

![kubeflow](images/kubeflow.png)
![argocd](images/argocd.png)
