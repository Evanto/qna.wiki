## Kubeflow use example
Once you successfully login into the EKS cluster (via `kubectl`) and Kubeflow UI and pass all the Kubeflow configuration windows, you'll see Kubeflow dashboard and be able to start using it. Initially a few demo pipelines are available, but you can upload your own with advanced usage of AWS and Kubeflow.

<img src="./images/kf-login.png" width="600px" alt="kubeflow-login-screenshot"/>&nbsp;

Please follow the [official Kubeflow documentation](https://github.com/akartsky/pipelines/tree/documents/samples/contrib/aws-samples) to starting working with AWS. For simplifying this start you can use a demo module with one of the built-in AWS Sagemaker algorithms. For that you need to create a folder for managing separate Terraform state with resources related to pipeline executions and add the `main.tf` file with the following content:
``` hcl
module kmeans_mnist {
  source = "path/to/kmeans-mnist-pipeline/folder/at/root/of/the/project"

  cluster_name = "<your-cluster-name>"
  username     = "<your-kubeflow-username>"
}
```
After this change you need to execute Terraform:
``` bash
terraform init
terraform apply
```
Terraform will generate a `training_pipeline.yaml` file that you can upload to Kubflow through UI.

<img src="./images/kf-upload.png" width="600px" alt="kubeflow-login-screenshot"/>&nbsp;

Now you have your first pipeline and prepared ServiceAccount that match your Kubeflow username, with the required permissions for AWS, please specify it on creating run.

<img src="./images/kf-run.png" width="600px" alt="kubeflow-login-screenshot"/>&nbsp;