# awesome-jenkins-utils
Awesome Utilities for [Jenkins Scripted pipeline](https://jenkins.io/doc/book/pipeline/syntax/#scripted-pipeline) using [`Global Shared Libraries`](https://jenkins.io/doc/book/pipeline/shared-libraries/#global-shared-libraries)

## Table of Contents
1. <a href="#how-to-use">How to use</a>
1. <a href="#helpers-and-tools">Tool Helpers</a>
   1. <a href="#gcloud">gcloud</a>
   1. <a href="#helm">helm</a>
   1. <a href="#kubectl">kubectl</a>
   1. <a href="#terraform">Terraform</a>
1. <a href="#generic-utilities">Generic Utilities</a>
   1. <a href="#generic-pipeline-utility">Pipeline Utility</a>
      1. <a href="#skippable-stage">Skip able stage</a>
      1. <a href="#slack-it">Slack It</a>
      1. <a href="#workspace-paths">Workspace Paths</a>
      1. <a href="#build-parameter-separators">Build Parameter Separators</a>
      1. <a href="#json-pretty-string">JSON Pretty String</a>
      1. <a href="#current-nodeagent-architecture">Current Node/Agent Architecture</a>
      1. <a href="#current-nodeagent-operating-system">Current Node/Agent Operating System</a>
      1. <a href="#silent-bash">Silent Bash</a>
   1. <a href="#subnet">Subnet</a>
   1. <a href="#ansi-text">ANSI Text</a>
1. <a href="#constants">Constants</a>
   1. <a href="#google-cloud-platform">Google cloud platform</a>



## How to use
Jenkins allows to sharing groovy code between pipelines using [Global Pipeline Libraries](https://jenkins.io/doc/book/pipeline/shared-libraries/#global-shared-libraries). Shared libraries can be configured in Jenkins under _Manage Jenkins_ > **Global Pipeline Libraries**. Refer screenshot below

![Global Pipeline Libraries config](/yogeshlonkar/awesome-jenkins-utils/wiki/awesome-jenkins-utils.png)


## Helpers and tools
Helper for installing and configuring multiple version os same tool in same pipeline. 
### `gcloud`
The gcloud command-line interface is a tool that provides the primary CLI to Google Cloud Platform. You can use this tool to perform many common platform tasks either from the command-line or in scripts and other automations.

[`GcloudHelper.groovy`](https://github.com/yogeshlonkar/awesome-jenkins-utils/blob/master/src/org/lonkar/jenkinsutils/GcloudHelper.groovy) can help in easy use of single or multiple version of gcloud in same Scripted Pipeline. Example code
```groovy
// IMPORTANT below 3 lines needs to be in Jenkinsfile that is loaded
@Library('awesome-jenkins-utils')
import org.lonkar.jenkinsutils.*
def gcloudHelper = new GcloudHelper(this)

node {
  stage('first') {
    gcloudHelper.use('228.0.0')
    sh 'gcloud version'
    gcloudHelper.use()
    sh 'gcloud version'
  }
}
```
Above pipeline will contain below text in log
```
+ gcloud version
Google Cloud SDK 228.0.0
bq 2.0.39
core 2018.12.07
gsutil 4.34

+ gcloud version
Google Cloud SDK 233.0.0
bq 2.0.40
core 2019.02.04
gsutil 4.36
```
### `helm`
Helm helps you manage Kubernetes applications — Helm Charts helps you define, install, and upgrade even the most complex Kubernetes application.

[`HelmHelper.groovy`](https://github.com/yogeshlonkar/awesome-jenkins-utils/blob/master/src/org/lonkar/jenkinsutils/HelmHelper.groovy) can help in easy use of single or multiple version of helm in same Scripted Pipeline. Example code
```groovy
// IMPORTANT below 4 lines needs to be in Jenkinsfile that is loaded
@Library('awesome-jenkins-utils')
import org.lonkar.jenkinsutils.*
def helmHelper = new HelmHelper(this)
def utils = new PipelineUtils(this)

node {
  utils.stage('first', true) {
    helmHelper.use('2.12.2')
    sh "helm version --client --short"
    helmHelper.use()
    sh "helm version --client --short"
  }
}
```
Above pipeline will contain below text in log
```
+ helm version --client --short
Client: v2.12.2+g7d2b0c7

+ helm version --client --short
Client: v2.12.3+geecf22f
```

### `kubectl`
Kubectl is a command line interface for running commands against Kubernetes clusters.

[`KubectlHelper.groovy`](https://github.com/yogeshlonkar/awesome-jenkins-utils/blob/master/src/org/lonkar/jenkinsutils/KubectlHelper.groovy) can help in easy use of single or multiple version of kubectl in same Scripted Pipeline. Example code
```groovy
// IMPORTANT below 4 lines needs to be in Jenkinsfile that is loaded
@Library('awesome-jenkins-utils')
import org.lonkar.jenkinsutils.*
def kubectlHelper = new KubectlHelper(this)
def utils = new PipelineUtils(this)

node {
  utils.stage('first', true) {
    kubectlHelper.use('2.12.2')
    sh "kubectl version --client --short"
    kubectlHelper.use()
    sh "kubectl version --client --short"
  }
}
```
Above pipeline will contain below text in log
```
+ kubectl version --client --short
Client Version: v1.13.1

+ kubectl version --client --short
Client Version: v1.13.2
```

### `terraform`
Terraform is a tool for building, changing, and versioning infrastructure safely and efficiently. Terraform can manage existing and popular service providers as well as custom in-house solutions.

[`TerraformHelper.groovy`](https://github.com/yogeshlonkar/awesome-jenkins-utils/blob/master/src/org/lonkar/jenkinsutils/TerraformHelper.groovy) can help in easy use of single or multiple version of terraform in same Scripted Pipeline. Example code
```groovy
// IMPORTANT below 4 lines needs to be in Jenkinsfile that is loaded
@Library('awesome-jenkins-utils')
import org.lonkar.jenkinsutils.*
def terraformHelper = new TerraformHelper(this)
def utils = new PipelineUtils(this)

node {
  utils.stage('first', true) {
      tfHelper.use('0.11.9')
      sh "terraform version"
      tfHelper.use()
      sh "terraform version"
  }
}
```
Above pipeline will contain below text in log
```
+ terraform version
Terraform v0.11.9

+ terraform version
Terraform v0.11.11
```

## Generic Utilities
Below are general purpose utilities for Jenkins pipeline
### Pipeline Utility
[`PipelineUtils.groovy`](https://github.com/yogeshlonkar/awesome-jenkins-utils/blob/master/src/org/lonkar/jenkinsutils/PipelineUtils.groovy) helps avoid duplication, ease of pipeline stage manipulation and common steps. It can be used in Jenkinsfile as `def utils = new PipelineUtils(this)`, This utility usages ANSI colour codes while logging stage execution which can be disabled by passing second boolean argument `def utils = new PipelineUtils(this, true)`

#### Skippable Stage
Jenkins Scripted pipelines don't have clean syntax for stage skipping. Using `PipelineUtils.stage(name, [boolean])` stages can be skipped based on runtime variables. If the second argument is not given step always executes.

```groovy
// IMPORTANT below 4 lines needs to be in Jenkinsfile that is loaded
@Library('awesome-jenkins-utils')
import org.lonkar.jenkinsutils.*
def utils = new PipelineUtils(this)

node {
    def runSecond = true;
    utils.stage('First') {
      echo "Always execute this step"
      runSecond = false // dynamically changing flag
    }
    utils.stage('Second', runSecond) {
      echo "This should not be printed"
    }
    utils.stage('Third', ! runSecond) {
      echo "Previous step was skipped"
    }
}
```

Above pipeline will contain below text in log
```
Executing stage First
...
Always execute this step
...
Stage First completed
...
Skipped stage Second
...
Executing stage Third
...
Previous step was skipped
...
Stage Third completed
```

#### Slack It
Requires [`jenkins-slack-plugin`](https://github.com/jenkinsci/slack-plugin) `PipelineUtils.slackIt(execute, config = [:])` and `PipelineUtils.slackIt(config = [:])` methods helps sending predefined format of message to slack. It supported `STARTED`, `SUCCESS`, `UNSTABLE`, `ABORTED`, `FAILED` Jenkins build statuses. First argument is boolean flag if true slack message is send. Second argument is optional config object which has following properties

**On Start and Success build status below message is shown in slack**
![Slack build success message](/yogeshlonkar/awesome-jenkins-utils/wiki/jenkins_slack_success.png)
**On Failed build below message is shown in slack**
![Slack build failed message](/yogeshlonkar/awesome-jenkins-utils/wiki/jenkins_slack_failed.png)
##### Usage
Config object
```groovy
def config = [
         buildStatus: ,// Optional String - expected values STARTED | SUCCESS | UNSTABLE | ABORTED | FAILURE | PROGRESS
         buildMessage: ,// Optional String to append header on slack message
         changeLogMessage: ,//Optional String for custom change log message to attach
         channel: //Optional String for @individual or #group, defaults to Jenkins global settings
];
```
Example code
```groovy
// IMPORTANT below 4 lines needs to be in Jenkinsfile that is loaded
@Library('ch-jenkins-library')
import io.cloudhedge.jenkinsutils.*
def utils = new PipelineUtils(this)

node {
    try {
        utils.slackIt(true, [ buildStatus: 'STARTED' ])
        utils.stage('Some stage') {
           // some code which changes the flag
           utils.slackIt(flag1, [ buildStatus: 'PROGRESS', buildMessage: 'Some stage completed' ])
        }
        utils.stage('Failing stage') {
           // this stage will fail
        }
    } catch(error) {
        utils.markExceptionInBuild(); // IMPORTANT this will allow utility to detect error in pipeline
        throw e
    } finally {
        utils.slackIt()
    }
}
```
#### Workspace Paths
#### Build Parameter Separators
#### JSON Pretty String
#### Current Node/Agent Architecture
#### Current Node/Agent Operating System
#### Silent Bash





### Subnet Utility
### ANSI Text

## Constants



***

Please note Scripted pipelines [are different](https://stackoverflow.com/questions/43484979/jenkins-scripted-pipeline-or-declarative-pipeline) from [Declarative Pipelines](https://jenkins.io/doc/book/pipeline/syntax/#declarative-pipeline)