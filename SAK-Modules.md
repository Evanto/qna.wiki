The [Modules](https://github.com/provectus/swiss-army-kube/tree/master/modules) directory contains Terraform modules that you can or must deploy with your EKS cluster.  

Папка modules 

Здесь содержатся Terraform-модули.
Модули - это компоненты кластера, которые мы устанавливаем в сам наш EKS кластер. В модулях есть ядро (kubernetes, networking, system (?)), а есть опциональные вещи. 
Ядро мы используем всегда, но есть модули которые мы подключаем опционально (выбираем, подключать или нет).

Ядро - сам Kubernetes, который разворачивает EKS модуль swiss-army-kube/modules/kubernetes. В его main.tf прописываются policies, создаются IAM-учетки, создаются ASG groups под разные типы инстансов - for various instance types, и так мы разворачиваем EKS кластер. Kubernetes module is used to deploy the EKS cluster in Amazon. Also creates an ASG group in selected accessibility zones.
https://github.com/provectus/swiss-army-kube/tree/master/modules/kubernetes 

Network (тоже ядро) - это создание VPC.  (swiss-army-kube/modules/network). В main.tf здесь создаются зоны, сети, правила файервола. 

опциональные вещи - все остальные модули (kuberflow, ingress, cicd, etc)? 

В папке modules файл modules.tf писывает набор модулей, которые мы хотим использовать в проекте и параметров, которые мы передаем в эти модули. Это вынесено удобно в один файл, чтобы люди не лазили отдельно по всем модулям и не тратили лишнее время на отдельную настройку всего. По сути, мы тут модифицируем только подключение и отключение модулей. Закомменчиваем ненужные модули. Тут мы регулируем состав установки. Тут видно, какие модули у нас поставятся при запуске проекта. 


Include some module in your project, set variables and deploy cluster.

1.  cicd
    + argo
    + jenkins
2.  ingress
    + nginx
3.  kubeflow
4.  kubernetes
5.  logging
    + efk
    + loki
6.  monitoring
    + prometheus
7.  network
8.  scaling
9.  storage
    + efs
    + fsx
10. system




### sketch



1.  cicd
2.  ingress
3.  kubeflow
4.  kubernetes
5.  logging
6.  monitoring
7.  network
8.  scaling
9.  storage
10. system