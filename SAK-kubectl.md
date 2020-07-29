
## Text

### Configure kubectl to manage your cluster with Kubernetes

In order to start interacting with your Kubernetes cluster, configure `kubectl` that you installed as a prerequisite earlier. 

The `kubectl` CLI uses a **kubeconfig** file to configure and access your Kubernetes cluster. Once you deployed your Kubernetes cluster with Terraform, a **kubeconfig** file is automatically generated for your RKE cluster. By default, `kubectl` checks `~/.kube/config` for a kubeconfig file.




## Comments

В квикстарте не хватает инфы, как подключить kubectl - как вообще начать работать с кубером. То есть мы все задеплоили, у нас успешно отработал терраформ - что дальше? Мы его (kubectl) ставим на этапе пререков, разворачиваем кластер терраформом, и у нас в папке example появляется конфигурационный файл (мы к нему конфигурим путь в example.tfvars): 

```
# The kubernetes config file path
config_path = "kubeconfig_swiss-army"
```
Kubernetes config file appears. We should either: 
* copy it to home directory where there are .kube .config folders
* import it with kubectl add cluster command

Далее есть 2 способа - либо мы этот конфигурационный файл копируем в хоум директорию в скрытую папку .kube и config `$HOME/.kube/config`, либо мы его импортируем с помощью команд kubectl add cluster - посмотреть в оф. доке кубера параметры импорта нового конфигурационного файла.  

#### Links
**[Organizing Cluster Access Using kubeconfig Files](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/)**

**[Kubeconfig File](https://rancher.com/docs/rke/latest/en/kubeconfig/)**


[Install and Set Up kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/)

[Configure Access to Multiple Clusters](https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/)
