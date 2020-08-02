# Quickstart

## Table of contents

- [Introduction](#introduction)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Usage](#usage)
- [Repository Structure](#repository_structure)
- [Troubleshooting](#troubleshooting)

## Introduction

This document walks you through setting up an Amazon Elastic Container Service for Kubernetes (Amazon EKS) cluster and installing the Bitnami Kubernetes Production Runtime (BKPR) on it.

## Features

## Prerequisites

### Setting up Amazon account and user 

First, you need to have an Amazon account and an IAM user with the "programmatic access" access type. 

* [Amazon AWS](https://aws.amazon.com/)

Create an Amazon account, an IAM user, select your user, create access key on the Security Credentials tab, and make sure you saved your credentials. [Creating an IAM User in Your AWS Account](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html)  

Next, you'll have to install: 

* [Helm CLI](https://helm.sh/docs/intro/install/)
* [Kubernetes CLI (kubectl)](https://kubernetes.io/docs/tasks/tools/install-kubectl/)
* [Amazon CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html)
* [AWS IAM Authenticator for Kubernetes](https://docs.aws.amazon.com/eks/latest/userguide/install-aws-iam-authenticator.html)
* [Terraform](https://learn.hashicorp.com/terraform/getting-started/install.html)
* [Kubeflow CLI (kfctl)](https://www.kubeflow.org/docs/aws/deploy/install-kubeflow/)
* [Jq](https://stedolan.github.io/jq/)

### Installing Prerequisites on MacOS

#### Automatic installation on MacOS

For **MacOS** users this repository has the [prerequisites_install.sh](https://github.com/provectus/swiss-army-kube/blob/master/prerequisites_install.sh) script that will automatically install all the required prerequisites. Clone the repo and run the script:   

``` 
bash swiss-army-kube/prerequisites_install.sh
```  
There is no version of this script for users of other operating systems yet. Non-Mac users should check the link of each prerequisite and install everything manually following instructions.

#### Manual installation on MacOS

Alternatively, you can install the prerequisites manually one by one using Homebrew Cask.

```
$ brew install helm
$ brew install kubernetes-cli
$ brew install awscli
$ brew install aws-iam-authenticator
$ brew install terraform
$ bash swiss-army-kube/kfctl_install.sh
$ brew install jq
``` 

The [kfctl_install.sh](https://github.com/provectus/swiss-army-kube/blob/master/kfctl_install.sh) script installs kfctl. To run kfctl, go to the `/usr/local/bin/kfctl` binary file in Finder, right-click and select Open. Then click Open again to confirm that you want to open the app.  
 
### Installing Prerequisites on Linux

An installation script for Linux users is to be done. At the moment use official guides linked above to install all prerequisites manually. You have to have them installed into the '/usr/local/bin' directory as a result.  

## Usage

### Overview
The high level step-by-step of using Swiss Army Kube is: 

* Create an AWS account and user
* Clone this repository
* Install prerequisites with a script (MacOS) or manually (other systems)
* Treat the example directory as your project template 
* Configure your deployment in the example.tfvars file
* Add modules that you need for your project 
* Deploy and manage your cluster with Terraform commands
* Deploy your app
* Expose, scale, update & manage your app

### Quickstart

**1. Clone this repository (if you haven't done it yet).** 

``` 
git clone https://github.com/provectus/swiss-army-kube.git
``` 
**2. Go to the example directory.**

``` 
cd swiss-army-kube/example
```  
The `example` directory contains project structure. You can use it as is or rename it to your project/environment name for convenience. 

**3. Configure your EKS cluster.**

Edit the `example.tfvars` to set variables according to your project requirements. Check the [example.tfvars](https://github.com/Evanto/qna/wiki/SAK-example.tfvars) documentation to learn more.

**4. Deploy your pre-configured EKS cluster on Amazon with Terraform commands.**

``` 
terraform init
terraform plan -var-file=example.tfvars -out plan
terraform apply "plan"
```  
* `terraform init` initializes Terraform working directory 
* `terraform plan` generates and shows an execution plan
* `terraform apply` builds infrastructure or applies changes to it 

The `terraform plan -var-file=example.tfvars -out plan` command tells Terraform to use the `example.tfvars` file to source variables. 

Check [Terraform CLI Commands](https://www.terraform.io/docs/commands/index.html) for more info.

#### Making Terraform Automatically Recognize the Variables Definition File (Optional)

By default, Terraform tries to find your variables in the file named `terraform.tfvars`. However, in the Swiss Army Kube repository, you  have the `example.tfvars` file instead (because for security reasons, terraform.tfvars` is in `.gitignore`). That's why in the previous step, we explicitly pointed Terraform what file to use with the `-var-file=example.tfvars` part of the `terraform plan -var-file=example.tfvars -out plan` command. If you want Terraform to start recognizing and using the proper variables file automatically, do the steps below.  

1. Run `mv example.tfvars terraform.tfvars` to rename the `example.tfvars` file to `terraform.tfvars` 

2. Each time you edit `terraform.tfvars` to set your deployment configuration, run `terraform plan -out plan` to apply it instead of `terraform plan -var-file=example.tfvars -out plan`.  

**5. Configure kubectl to manage your Kubernetes cluster.** 

Manage your deployed Kubernetes cluster with kubectl CLI. Make sure that the kubectl version is within one minor version of your cluster's API server:
```
kubectl version --short --client
```
Kubectl uses a file named `config` to access Kubernetes clusters. Once you deployed a cluster with Terraform, the `config` file is automatically generated for the cluster in your project directory (`swiss-army-kube/example`). By default, kubectl checks `$HOME/.kube` for the `config` file, so move it there.  

Alternatively, use an environment variable: 
```
export KUBECONFIG=.config:$HOME/.kube/config
```
To view your current cluster configuration:
```
kubectl config view 
```
Check that the deployment succeeded by listing currently deployed pods:
`kubectl get pods`


**6. Work with your EKS cluster.**

#### Teardown and Cleanup


To destroy any module: remove it from `modules.tf` and run:

```
terraform plan -out plan && terraform apply plan
```

To destroy your EKS cluster: 
  
```
terraform destroy -var-file=example.tfvars
```

To destroy your EKS cluster with a script ignoring objects that can't be destroyed automatically without manual cleanup (recommended): 

```
bash swiss-army-kube/example/destroy.sh
```

It will ignore Route 53 zone resources, Amazon RDS for Kubeflow, argo-artifacts S3 bucket. Run the script, then destroy these objects manually one by one.

## Repository Structure

The Swiss Army Kube repository has three main directories that provide a minimal set of resources allowing to comfortably start the development of a new IaC project: 

* `charts` - Local Helm repository for charts that could not be retrieved from public repositories.
* `example` - Example project, include some modules and variables to deploy AWS EKS and install charts. Use as a template.
* `modules` - Terraform modules.

The `example` directory contains a set of `.tf` files 

* `main.tf` - data from modules
* `modules.tf` - a list of modules and their redefined values
* `providers.tf` - list of providers and their values
* `variables.tf` - definition of variables used in modules and their default values
* `example.tfvars` (which you can rename into `terraform.tfvars` for convenoence) - list of values for variables. Customize it for your project data!


## Troubleshooting

To enable terraform logs verbose:
``` 
export TF_LOG=trace
```

To remove corrupt state:
```
terraform state rm module.loki.helm_release.loki-stack
```

To refresh tfstate:
```
terraform refresh -var-file example.tfvars
```

To recreate resources:
```
terraform taint module.system.null_resource.helm_init
```

If `terraform destroy` command fails, run `destroy_fix.sh` and try `terraform destroy` again. After successful destroy process go to AWS console and delete argo-artifacts S3 bucket (if needed), also delete Route53 resources remaining from your deployment.