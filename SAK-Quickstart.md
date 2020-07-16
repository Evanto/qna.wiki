# Quickstart

## Table of contents

- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [Installation and setup](#installation-and-setup)
- [Next steps](#next-steps)
- [Upgrading SAK](#upgrading-bkpr)
- [Teardown and cleanup](#teardown-and-cleanup)
- [Useful links](#useful-links)

## Introduction

This document walks you through setting up an Amazon Elastic Container Service for Kubernetes (Amazon EKS) cluster and installing the Bitnami Kubernetes Production Runtime (BKPR) on it.

## Prerequisites

To use Swiss Army Kube, you need an Amazon account set up with a user and install a set of packages. 

### Setting up Amazon account and user 

First, you have to have an Amazon account and an IAM user with the "programmatic access" access type. 

* [Amazon AWS](https://aws.amazon.com/)

Create an Amazon account, an IAM user, select your user, create access key on the Security Credentials, and make sure you saved your credentials. [Creating an IAM User in Your AWS Account](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html)  

### Installing Prerequisites on Linux

An installation script for Linux users is to be done. 
At the moment use official guides to install all prerequisites manually. You'll have them installed into the '/usr/local/bin' directory as a result. 

* [Helm CLI](https://helm.sh/docs/intro/install/)
* [Kubernetes CLI (kubectl)](https://kubernetes.io/docs/tasks/tools/install-kubectl/)
* [Amazon CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html)
* [AWS IAM Authenticator for Kubernetes](https://docs.aws.amazon.com/eks/latest/userguide/install-aws-iam-authenticator.html)
* [Terraform](https://learn.hashicorp.com/terraform/getting-started/install.html)
* [Kubeflow CLI (kfctl)](https://www.kubeflow.org/docs/aws/deploy/install-kubeflow/)
* [Jq](https://stedolan.github.io/jq/)

### Installing prerequisites on Mac

#### Automatic installation

The [prerequisites_install.sh](https://github.com/provectus/swiss-army-kube/blob/master/prerequisites_install.sh) script installs all required prerequisites automatically.
``` 
bash swiss-army-kube/prerequisites_install.sh
```  
#### Manual installation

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
 
 

### DNS requirements

## Installation and setup
## Next steps
## Upgrading SAK
## Teardown and cleanup
## Useful links