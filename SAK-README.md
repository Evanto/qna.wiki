<!-- Delete on release branches -->
<img src='https://raw.githubusercontent.com/provectus/swiss-army-kube/master/logo-swiss-army.png?token=AE7LHFSQMII5MMFZPBYBR227GKEMC' height='114'>

<!-- Delete on release branches -->
<!-- Swiss-Army-Kube_README -->
**[Quickstart](https://github.com/Evanto/qna/wiki/SAK-Quickstart)** • **[Modules](https://github.com/Evanto/qna/wiki/SAK-Modules)** • **[Configure Deployment](https://github.com/Evanto/qna/wiki/SAK-Configure-Deployment-in-example.tfvars)** • **[Troubleshooting](https://github.com/Evanto/qna/wiki/SAK-Troubleshooting)** • **[Contribute](https://github.com/Evanto/qna/wiki/SAK-Contributing)** • **[Provectus](https://provectus.com/)**

# Swiss Army Kube - free IaC tool for easy EKS Kubernetes cluster deployment.  

Swiss Army Kube (SAK) is an open-source IaC (Infrastructure as Code) collection of services for quick, easy, and controllable deployment of EKS Kubernetes clusters on Amazon for your projects. With Swiss Army Kube, cluster configuration and provisioning takes just a fraction of time normally spent on manual deployment via AWS management console. SAK automates deployments, making them repeatable, consistent, and less error-prone.

Swiss Army Kube uses Terraform to describe the desired state of your infrastructure (resources that need to be provisioned like IAM roles, ASG, Route 53, subnets, etc.) and build a Kubernetes cluster on AWS EC2 instances.   

SAK provides an example directory that you can use as an easily modifiable template to set up your cluster deployment configuration in minutes. All you need is to edit a couple of files to include modules and set variables. This way you can quickly configure and provision multiple dedicated EKS Kubernetes clusters with different configurations of modules, variables, networks, and Kubernetes versions.

We believe that any developer or organization should be able to focus on their applications without having to worry too much about the nitty-gritty of infrastructure deployment.

Currently, Swiss Army Kube is available for the [Amazon EKS (Elastic Kubernetes Service) for Kubernetes](https://aws.amazon.com/eks/) cluster only. We plan to expand to other platforms soon. 

<br>

## Key Features

### Deploy

* Provision an AWS EKS cluster in minutes
* Use existing project structure to set up your infrastructure
* Configure your deployment in a single `.tfvars` file
* Add and configure modules in a single `.tf` file 

### Manage

* Manage your cluster with Terraform and Kubernetes CLI commands
* Easily edit, reconfigure, rerun or destroy resources
* Use handy scripts that make your work faster 

### Scale

* Configure and deploy as many projects as you need fast and easy
* Scale deployments by adding new modules
* Reduce your cloud infrastructure spend with spot instances 
* Maximize your workload cost-efficiency 

<br>

## How it works

Configure and deploy as many projects as you want. 

1. Sign up for Amazon account
   + Create and configure an IAM user
2. Install Prerequisites
   + Clone this repository
   + Install prerequisites via script (MacOS users) or manually (other users)
   + Rename `example.tfvars` to `terraform.tfvars`
3. Configure your EKS cluster deployment using example directory as a project template
   + Configure modules 
   + Configure variables 
4. Deploy your EKS Kubernetes cluster with Terraform commands
5. Configure `kubectl` to manage your Kubernetes cluster 
6. Manage your EKS Kubernetes cluster and deploy your containerized apps on it
<br>

## Get started

Visit our [Quickstart](https://github.com/Evanto/qna/wiki/SAK-Quickstart) to install and configure prerequisites, set up your project deployment with desired modules in `modules.tf` and variables in `example.tfvars`, and deploy your infrastructure with Terraform commands:

``` 
terraform init
terraform plan -out plan
terraform apply "plan"
```  

After deployment, manage your cluster with Terraform and Kubernetes CLI commands or AWS management console.

## Contributing

Contributing to Swiss Army Kube is very welcome. Currently, we're looking for contributions to the documentation of Modules. All you need is being comfortable with GitHub and git. To get involved with documentation, please read our
[Contributing Guide](https://github.com/Evanto/qna/wiki/SAK-Contributing).

## License
 