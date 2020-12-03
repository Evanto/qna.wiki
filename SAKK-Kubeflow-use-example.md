## Kubeflow use example

Once you successfully login into the EKS cluster (via `kubectl`) and Kubeflow UI and pass all the Kubeflow configuration windows, you'll see Kubeflow dashboard and be able to start using it. Initially, a few demo pipelines are available, but you can upload your own with advanced usage of AWS and Kubeflow.

<p align="center">
<img src="./images/kf-login.png" width="600px" alt="kubeflow-login-screenshot"/>&nbsp;
</p>

Please follow the [official Kubeflow documentation](https://www.kubeflow.org/docs/aws/) to starting working Kubeflow on AWS. You can start by using a demo module with one of the built-in AWS Sagemaker algorithms. For that you need to create a folder for managing separate Terraform states with resources related to pipeline executions and add the `main.tf` file with the following content:

``` hcl
module kmeans_mnist {
  source = "path/to/kmeans-mnist-pipeline/folder/at/root/of/the/project"

  cluster_name = "<your-cluster-name>"
  username     = "<your-kubeflow-username>"
}
```

After that you need to execute Terraform:

``` bash
terraform init
terraform apply
```

Terraform will generate a `training_pipeline.yaml` file that you can upload to Kubflow through UI.

<p align="center">
<img src="./images/kf-upload.png" width="600px" alt="kubeflow-login-screenshot"/>&nbsp;
</p>

Now you have your first pipeline and prepared Kubernetes service account that matches your Kubeflow username, with the required permissions for AWS, please specify it on creating run.

<p align="center">
<img src="./images/kf-run.png" width="600px" alt="kubeflow-login-screenshot"/>&nbsp;
</p>
