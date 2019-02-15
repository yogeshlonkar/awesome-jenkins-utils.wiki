# awesome-jenkins-utils
Awesome Utilities for Jenkins Scripted pipeline using [`Global Shared Libraries`](https://jenkins.io/doc/book/pipeline/shared-libraries/#global-shared-libraries)

## Table of Contents
1. <a href="#how-to-use">How to use</a>
1. <a href="#helpers-and-tools">Tool Helpers</a>
   1. <a href="#gcloud">gcloud</a>
   1. <a href="#helm">helm</a>
   1. <a href="#kubectl">kubectl</a>
   1. <a href="#terraform">Terraform</a>
1. <a href="#utilities">Utilities</a>
   1. <a href="#generic-pipeline-utility">Generic Pipeline Utility</a>
   1. <a href="#subnet">Subnet</a>
   1. <a href="#ansi-text">ANSI Text</a>
1. <a href="#constants">Constants</a>
   1. <a href="#google-cloud-platform">Google cloud platform</a>



### How to use
Jenkins allows to sharing groovy code between pipelines using [Global Pipeline Libraries](https://jenkins.io/doc/book/pipeline/shared-libraries/#global-shared-libraries). Shared libraries can be configured in Jenkins under _Manage Jenkins_ > **Global Pipeline Libraries**. Refer screenshot below

![Global Pipeline Libraries config](tbd)


### Helpers and tools
Helper for installing and configuring multiple version os same tool in same pipeline. 
### ANSI Text