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

Create an Amazon account: 

* [Amazon AWS account](https://aws.amazon.com/)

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

Installing all required prerequisites on Mac with a script
`bash swiss-army-kube/prerequisites_install.sh` 

Commands to install each prerequisite manually one by one 

Helm
`brew install helm`

#### kubectl  
`brew install kubernetes-cli`

#### awscli  
`brew install awscli`

#### aws-iam-authenticator  
`brew install aws-iam-authenticator`

#### terraform  
`brew install terraform`

#### kfctl 
`bash swiss-army-kube/kfctl_install.sh`

(To run kfctl, go to the `/usr/local/bin/kfctl` binary file in Finder, right-click, then select Open. Then click Open again to confirm that you want to open the app. )  

#### jq
`brew install jq`

#### To install all prerequisites
`bash swiss-army-kube/prerequisites_install.sh`  

### DNS requirements

## Installation and setup
## Next steps
## Upgrading SAK
## Teardown and cleanup
## Useful links