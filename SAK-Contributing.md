# Contributing Guide

## What You Can Help With

Currently, we accept contributions to the documentation of modules, specifically README.md files of each module. How you can contribute to Modules' documentation: 
* Create a new Readme that is currently missing, add structure and write a partial or full description 
* Add missing sections, paragraphs, and information to existing READMEs 
* Propose text and formatting enhancements
* Correct typos and formatting issues
* Add/propose graphics to illustrate documentation

## Getting Started

Swiss Army Kube documentation welcomes improvements from all contributors, new and experienced. Anyone can contribute to the `github.com/provectus/swiss-army-kube` repository in these two ways: 
1. Open an issue about the documentation
2. Propose a change with a pull request (PR) 

All you need is being comfortable with GitHub and Git.

If you want to contribute minor changes like fixing typos or adding a couple of sentences, you can use GitHub only and do your edits from your local fork. Fork this repository, make changes to existing README files right in the browser, and open a pull request. 

However, for more complex changes create a local clone of your fork and work locally before committing and pushing your changes. 

## Contributing Issues

Find an [issue](https://github.com/provectus/swiss-army-kube/issues) to work on or create your own. If you are a new contributor take a look at issues marked with `good first issue`.

## Contributing Pull Requests (PRs)

* [Contributing Pull Requests](https://github.com/Evanto/qna/wiki/SAK-Contributing-Pull-Requests)

Step-by-step Workflow:

1. Fork and clone this repo (`git clone`)  
2. Create a branch against master (`git checkout -b featurename`) 
3. Make changes in the branch
4. Use Linter to ensure correct syntax and formatting (`terraform fmt`, `pre-commit run -a`)
5. Commit your changes (`git commit -am 'Added a feature'`) 
6. Push your changes to GitHub (`git push origin feature`)  
7. Open a Pull Request and wait for your PR to get reviewed 
8. Edit the PR to address the feedback (if any) 
9. See your PR getting merged
 
 
Work with the fork. If your changes are larger than a few lines, work from a local fork (install git, create a local clone, and set the upstream). Make any changes you want in your fork. Once you're finished making changes and are ready to send them to us, go to your fork and create a pull request to let us know about it.

Once your pull request is created, a Swiss Army Kube reviewer will take responsibility for providing clear, actionable feedback. Edit your pull request to address the feedback that has been provided to you by our reviewer. Note that you may get feedback from more than one reviewer.  

Once the stream of back and forth of comments and edits of your PR has dried up, and your PR is approved by the reviewer, it gets accepted and merged with this repository. Reviewers do their best to provide feedback and approval in a timely fashion but note that response time can vary based on circumstances.




## Select a Module to Contribute

The of all Swiss Army Kube modules below includes information on the current state of documentation for each Module. 
Please select a module to contribute:

*  [cicd](https://github.com/provectus/swiss-army-kube/tree/master/modules/cicd)                           (no Readme)
    + [argo](https://github.com/provectus/swiss-army-kube/tree/master/modules/cicd/argo)                   (no Readme)
    + [jenkins](https://github.com/provectus/swiss-army-kube/tree/master/modules/cicd/jenkins)             (no Readme)
*  [ingress](https://github.com/provectus/swiss-army-kube/tree/master/modules/ingress)                     (empty Readme)
    + [nginx](https://github.com/provectus/swiss-army-kube/tree/master/modules/ingress/nginx)              (has short annotation)
*   [kubeflow](https://github.com/provectus/swiss-army-kube/tree/master/modules/kubeflow)                  (has short Readme)
*   **[kubernetes](https://github.com/provectus/swiss-army-kube/tree/master/modules/kubernetes)**          (has short annotation)
*   [logging](https://github.com/provectus/swiss-army-kube/tree/master/modules/logging)                    (empty Readme)
    + [efk](https://github.com/provectus/swiss-army-kube/tree/master/modules/logging/efk)                  (empty Readme)
    + [loki](https://github.com/provectus/swiss-army-kube/tree/master/modules/logging/loki)                (empty Readme)
*   [monitoring](https://github.com/provectus/swiss-army-kube/tree/master/modules/monitoring)              (empty Readme)
    + [prometheus](https://github.com/provectus/swiss-army-kube/tree/master/modules/monitoring/prometheus) (no Readme)
*   **[network](https://github.com/provectus/swiss-army-kube/tree/master/modules/network)**                (empty Readme)
*   [scaling](https://github.com/provectus/swiss-army-kube/tree/master/modules/scaling)                    (no Readme)
*   [storage](https://github.com/provectus/swiss-army-kube/tree/master/modules/storage)                    (no Readme)
    + [efs](https://github.com/provectus/swiss-army-kube/tree/master/modules/storage/efs)                  (empty Readme)
    + [fsx](https://github.com/provectus/swiss-army-kube/tree/master/modules/storage/fsx)                  (no Readme)
*  **[system](https://github.com/provectus/swiss-army-kube/tree/master/modules/system)**                   (has short annotation)

## Structure of a Module's README.md File

Approximate structure of a README.md document should be:

* Module Description
* Implementation
* Usage
* Configuration
* Overrides

You can add subsections to this structure. In some cases, modules won't need some of these sections or require additional ones.   

#### Examples of Contribute docs

* [Terraform](https://www.terraform.io/docs/extend/community/contributing.html)
* [Kubernetes](https://kubernetes.io/docs/contribute/)
* [BKPR Components (Modules)](https://github.com/bitnami/kube-prod-runtime/blob/master/docs/components.md#nginx-ingress-controller)
* []()
* []()
* []()
* []()
* []()
