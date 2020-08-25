# Contributing Pull Requests  

This guide is written for contributing to documentation. It doesn't contain any instructions on installing software prerequisites. If your intended contribution requires Swiss Army Kube or any of its modules, please refer to their respective official documentation.


## Prerequisites
* Git installed on your local machine
* GitHub account 

This guide assumes that you have Git installed on your machine and you have a GitHub account. 

## PR Contribution Workflow

1. Fork and clone this repository (`git clone`)  
2. Create a feature branch against master (`git checkout -b featurename`) 
3. Make changes in the feature branch
4. Use Linter to ensure correct syntax and formatting (`terraform fmt`, `pre-commit run -a`)
5. Commit your changes (`git commit -am "Add a feature"`) 
6. Push your changes to GitHub (`git push origin feature`)  
7. Open a Pull Request and wait for your PR to get reviewed 
8. Edit the PR to address the feedback (if any) 
9. See your PR getting merged

### 1. Fork and Clone this Repository

In order to contribute to an open-source project, you need to make your own copy of the repository you're going to contribute to. You do this by forking the repository to your GitHub account and then cloning the fork to your local machine. 

1. Fork this GitHub repository: on GitHub, navigate to the [main page of the repository](https://github.com/provectus/swiss-army-kube) and click the Fork button in the upper-right area of the screen. This will create a fork (a copy of this repository in your GitHub account). 
2. Clone the fork and switch to the project directory by running in your terminal:
```
git clone https://github.com/provectus/swiss-army-kube.git
cd swiss-army-kube
```

### 2. Create a New Branch
It is important to make all your changes in a separate branch created off the master branch. 
Before any modifications to the repository that you've just cloned, create a new branch off of the master branch. 
#### Brunch Naming Conventions
Give it a descriptive name so that others working on the project understand what you are working on. The name must include the name of the module that you're contributing to. 

Create a new branch off of the current one and switch to it:
```
git checkout -b <your-branch-name>
```
To switch between branches, use the same command without the `-b` flag. For example, to switch back to the master branch: 
```
git checkout master
```
This way you can switch between multiple branches when you work on multiple features at once.

### 3. Make Changes

Make changes you want to propose. Make sure you do this is dedicated branches based on the master branch. 
### 4. Use Linter for Correct Syntax & Formatting

When applicable, use linters for Terraform to ensure proper formatting before you push your changes. Check your repository with one of them:
* **[Terraform formatting tools](https://www.terraform.io/docs/commands/fmt.html)** - run `terraform fmt && tflint` 
* **[pre-commit-terraform](https://github.com/antonbabenko/pre-commit-terraform)** - run `pre-commit run -a` after installing and configuring the tool. 

### 5. Commit Changes
Commit changes often. 

```
git add .
git commit -m "Add description"
```
Or add and commit all changed files with one command:
```
git commit -am "Add description"
```
### 6. Push Changes to GitHub

Push your changes to your fork. 
```
git push <repo-name> <branch-name>
```
For example, if your remote repository is called origin and you want to push a branch named Mod-argo: 
```
git push origin Mod-argo
```

### 7. Open Pull Request

Navigate to your fork on GitHub. Press the "New pull request" button in the upper-left part of the page. Add a title and a comment. Once you press the "Create pull request" button and the maintainers of this repository will receive your PR.  

 the maintainers of the original repository will decide whether or not to accept your pull request. They may ask for you to edit or revise your code prior to accepting the pull request.

### 8. Address Feedback

After you submit the PR, the maintainers will review it and decide whether to accept it as is or ask you to modify it. In the first case, you will see your PR getting merged. In the second case, one of the Swiss Army Kube reviewers will provide you with actionable feedback. Edit your pull request to address the feedback. You may get feedback from more than one reviewer. Reviewers do their best to provide feedback and approval in a timely fashion but note that response time may vary based on circumstances. 

### 9. Your PR Gets Merged

Once your PR is approved by the reviewer, it gets accepted and merged with the main repository. Merged PRs will get included in the next Swiss Army Kube release. 

## Basic Workflow Example
```
git clone https://github.com/provectus/swiss-army-kube.git
cd swiss-army-kube
git checkout -b Mod-agro
git status
git commit -am "Add description"
git push origin Mod-argo
```


#### Links to example contributing guides
* [Setting guidelines for repository contributors](https://docs.github.com/en/github/building-a-strong-community/setting-guidelines-for-repository-contributors)
* [Cloning a repository](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository)
* [How To Create a Pull Request on GitHub](https://www.digitalocean.com/community/tutorials/how-to-create-a-pull-request-on-github)
* [git commit -m vs. git commit -am](https://stackoverflow.com/questions/19877818/git-commit-m-vs-git-commit-am)
* [Contributing right on GitHub without cloning](https://github.com/wsargent/docker-cheat-sheet#contributing)
* []()
#### Examples of Contribute docs

* [Terraform](https://www.terraform.io/docs/extend/community/contributing.html)
* [Kubernetes](https://kubernetes.io/docs/contribute/)
* [BKPR Components (Modules)](https://github.com/bitnami/kube-prod-runtime/blob/master/docs/components.md#nginx-ingress-controller)
* []()
* []()
* []()
* []()
* []()
