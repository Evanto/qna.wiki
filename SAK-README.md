<!-- Delete on release branches -->
<img src='https://s3-us-west-2.amazonaws.com/cortex-public/logo.png' height='64'>

<!-- Delete on release branches -->
<!-- CORTEX_VERSION_README_MINOR -->
[install](https://docs.cortex.dev/install) • [docs](https://docs.cortex.dev) • [examples](https://github.com/cortexlabs/cortex/tree/0.18/examples) • [we're hiring](https://angel.co/cortex-labs-inc/jobs) • [chat with us](https://gitter.im/cortexlabs/cortex)

# Swiss Army Kube

Swiss Army Kube makes deploying, scaling, and managing machine learning systems in production simple. We believe that developers in any organization should be able to add natural language processing, computer vision, and other machine learning capabilities to their applications without having to worry about infrastructure.

<br>

## Key Features

### Deploy

* Provision an AWS EKS cluster in minutes
* Use existing projects structure to set up your infrastructure
* Configure your deployment in a single `.tfvars` file
* Add and configure modules in a single `.tf` file 

### Manage

* Manage your cluster with Terraform and Kubernetes CLI commands
* Easily edit, reconfigure, rerun or destroy resources
* Use handy scripts that make your work faster 

### Scale

* Configure and deploy as many projects as you need fast and easy
* Reduce your cloud infrastructure spend with spot instances 
* Maximize your workload cost-efficiency 

<br>

## How it works


1. [Sign up for Amazon account](https:// )
   + [Create IAM user](https:// )
2. [Install Prerequisites](https:// )
   + Clone this repository
   + Install prerequisites via script (MacOS users) or manually (other users)
   + [Configure kubectl](https:// )
3. [Configure your EKS cluster deployment](https:// )
   + Fill in variables in the example.tfvars
   + Add modules you need
4. [Deploy your EKS cluster with a couple of Terraform commands](https:// )
5. [Manage your EKS cluster](https:// )
<br>

## Get started

After installing prerequisites, configure your project with desired modules in `modules.tf` and variables in `example.tfvars`, and deploy your infrastructure with simple Terraform commands:

``` 
terraform init
terraform plan -var-file=example.tfvars -out plan
terraform apply "plan"
```  

Manage your cluster with Terraform and Kubernetes console commands or AWS management console.

See our [installation guide](https://docs.cortex.dev/install), then deploy one of our [examples](https://github.com/cortexlabs/cortex/tree/0.18/examples) or bring your own models to build [custom APIs](https://docs.cortex.dev/deployments/exporting).

### Install

<!-- CORTEX_VERSION_README_MINOR -->
```bash
bash -c "$(curl -sS https://raw.githubusercontent.com/cortexlabs/cortex/0.18/get-cli.sh)"
```

<!-- CORTEX_VERSION_README_MINOR -->
See our [installation guide](https://docs.cortex.dev/install), then deploy one of our [examples](https://github.com/cortexlabs/cortex/tree/0.18/examples) or bring your own models to build [custom APIs](https://docs.cortex.dev/deployments/exporting).




