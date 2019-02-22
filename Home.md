# awesome jenkins utils

Awesome Utilities for [Jenkins Scripted pipeline](https://jenkins.io/doc/book/pipeline/syntax/#scripted-pipeline) using [`Global Shared Libraries`](https://jenkins.io/doc/book/pipeline/shared-libraries/#global-shared-libraries). Please note Scripted pipelines [are different](https://stackoverflow.com/questions/43484979/jenkins-scripted-pipeline-or-declarative-pipeline) from [Declarative Pipelines](https://jenkins.io/doc/book/pipeline/syntax/#declarative-pipeline)

## Table of Contents
1. <a href="#how-to-use">How to use</a>
1. <a href="#helpers-and-tools">Tool Helpers</a>
   1. <a href="#gcloud">gcloud</a>
   1. <a href="#helm">helm</a>
   1. <a href="#kubectl">kubectl</a>
   1. <a href="#terraform">Terraform</a>
      1. <a href="#basic-usage">Basic Usage</a>
      1. <a href="#advance-usage">Advance Usage</a>
1. <a href="#generic-utilities">Generic Utilities</a>
   1. <a href="#pipeline-utility">Pipeline Utility</a>
      1. <a href="#skippable-stage">Skippable stage</a>
      1. <a href="#slack-it">Slack It</a>
      1. <a href="#workspace-paths">Workspace Paths</a>
      1. <a href="#build-parameter-separators">Build Parameter Separators</a>
      1. <a href="#json-pretty-string">JSON Pretty String</a>
      1. <a href="#current-nodeagent-operating-system--architecture">Current Node/Agent Operating System & Architecture</a>
      1. <a href="#silent-bash">Silent Bash</a>
   1. <a href="#subnet-utility">Subnet Utility</a>
   1. <a href="#ansi-text">ANSI Text</a>
1. <a href="#constants">Constants</a>
   1. <a href="#google-cloud-platform">Google cloud platform</a>


## How to use
Jenkins allows to sharing groovy code between pipelines using [Global Pipeline Libraries](https://jenkins.io/doc/book/pipeline/shared-libraries/#global-shared-libraries). Shared libraries can be configured in Jenkins under _Manage Jenkins_ > **Global Pipeline Libraries**. Refer [this screenshot](/yogeshlonkar/awesome-jenkins-utils/wiki/awesome-jenkins-utils.png)


## Helpers and tools
Helper for installing and configuring multiple version of same tool in same pipeline.

### `gcloud`
The gcloud command-line interface is a tool that provides the primary CLI to Google Cloud Platform. You can use this tool to perform many common platform tasks either from the command-line or in scripts and other automations.

[`GcloudHelper.groovy`](https://github.com/yogeshlonkar/awesome-jenkins-utils/blob/master/src/org/lonkar/jenkinsutils/GcloudHelper.groovy) can help in easy use of single or multiple version of gcloud in same Scripted Pipeline.

_Example_
```groovy
// IMPORTANT below 3 lines needs to be in Jenkinsfile
@Library('awesome-jenkins-utils')
import org.lonkar.jenkinsutils.*
def gcloudHelper = new GcloudHelper(this)

node {
  stage('first') {
    gcloudHelper.use('228.0.0')
    sh 'gcloud version'
    /** above step will produce below text in log
     + gcloud version
     Google Cloud SDK 228.0.0
     bq 2.0.39
     core 2018.12.07
     gsutil 4.34
    */

    gcloudHelper.use()
    sh 'gcloud version'
    /** above step will produce below text in log
     + gcloud version
     Google Cloud SDK 233.0.0
     bq 2.0.40
     core 2019.02.04
     gsutil 4.36
    */
  }
}

```

### `helm`
Helm helps you manage Kubernetes applications — Helm Charts helps you define, install, and upgrade even the most complex Kubernetes application.

[`HelmHelper.groovy`](https://github.com/yogeshlonkar/awesome-jenkins-utils/blob/master/src/org/lonkar/jenkinsutils/HelmHelper.groovy) can help in easy use of single or multiple version of helm in same Scripted Pipeline.

_Example_
```groovy
// IMPORTANT below 4 lines needs to be in Jenkinsfile
@Library('awesome-jenkins-utils')
import org.lonkar.jenkinsutils.*
def helmHelper = new HelmHelper(this)
def utils = new PipelineUtils(this)

node {
  utils.stage('first', true) {
    helmHelper.use('2.12.2')
    sh "helm version --client --short"
    /** above step will produce below text in log
     + helm version --client --short
     Client: v2.12.2+g7d2b0c7
    */

    helmHelper.use()
    sh "helm version --client --short"
    /** above step will produce below text in log
     + helm version --client --short
     Client: v2.12.3+geecf22f
    */
  }
}
```

### `kubectl`
Kubectl is a command line interface for running commands against Kubernetes clusters.

[`KubectlHelper.groovy`](https://github.com/yogeshlonkar/awesome-jenkins-utils/blob/master/src/org/lonkar/jenkinsutils/KubectlHelper.groovy) can help in easy use of single or multiple version of kubectl in same Scripted Pipeline.

_Example_
```groovy
// IMPORTANT below 4 lines needs to be in Jenkinsfile
@Library('awesome-jenkins-utils')
import org.lonkar.jenkinsutils.*
def kubectlHelper = new KubectlHelper(this)
def utils = new PipelineUtils(this)

node {
  utils.stage('first', true) {
    kubectlHelper.use('2.12.2')
    sh "kubectl version --client --short"
    /** above step will produce below text in log
     + kubectl version --client --short
     Client Version: v1.13.1
    */

    kubectlHelper.use()
    sh "kubectl version --client --short"
    /** above step will produce below text in log
     + kubectl version --client --short
     Client Version: v1.13.2
    */
  }
}
```

### `terraform`
Terraform is a tool for building, changing, and versioning infrastructure safely and efficiently. Terraform can manage existing and popular service providers as well as custom in-house solutions.

[`TerraformHelper.groovy`](https://github.com/yogeshlonkar/awesome-jenkins-utils/blob/master/src/org/lonkar/jenkinsutils/TerraformHelper.groovy) can help in easy use of single or multiple version of terraform in same Scripted Pipeline.
#### Basic Usage
```groovy
// IMPORTANT below 4 lines needs to be in Jenkinsfile
@Library('awesome-jenkins-utils')
import org.lonkar.jenkinsutils.*
def terraformHelper = new TerraformHelper(this)
def utils = new PipelineUtils(this)

node {
  utils.stage('first', true) {
      tfHelper.use('0.11.9')
      sh "terraform version"
      /** above step will produce below text in log
       + terraform version
       Terraform v0.11.9
      */

      tfHelper.use()
      sh "terraform version"
      /** above step will produce below text in log
       + terraform version
       Terraform v0.11.11
      */
  }
}
```
#### Advance usage
`tfHelper.map(buildParamName, tfVar, jsonType)`, `tfHelper.buildParamsToTFVars(tfvars)` and `tfHelper.overrideTFJsonString(terraformInput)` provides easy way to map terraform variables with build parameters and use them in terraform execution.

The `buildParamsToTFVars` method takes optional `String` array using which it can return terraform input object containing only those terraform input variables.

Currently `String` and `Boolean` type of variables are supported due to terraform limitations with RPC, With new <a href="https://www.terraform.io/upgrade-guides/0-12.html#upgrading-terraform-providers">Terraform v0.12</a> this limitation also will be gone

_Example_
```groovy
// IMPORTANT below 4 lines needs to be in Jenkinsfile
@Library('awesome-jenkins-utils')
import org.lonkar.jenkinsutils.*
def terraformHelper = new TerraformHelper(this)
def utils = new PipelineUtils(this)

tfHelper.map('Region', 'region')
tfHelper.map('Project Id', 'project')
tfHelper.map('GCP Credentials', 'credential_json')
tfHelper.map('Cluster Name', 'cluster_name')

node {
    def scriptLocation = utils.workspaceScriptPath()
    def parametersArr = []
    try {
           tfHelper.use() // or tfHelper.use('0.11.9') for specific version
           // terraform input parameters
           parametersArr.add(stringParam(name:'Cluster Name', description: 'Must be lowercase. Allowed charaters aplhanumerics, hyphen'))
           parametersArr.add(stringParam(name:'Project Id', description: 'Google Cloud project where cluster will be created'))
           parametersArr.add(choice(name: 'Region', description: 'Google cloud region to create cluster in', choices: GCP.Regions ))
           parametersArr.add(credentials(name:'GCP Credentials', description: '', credentialType: 'org.jenkinsci.plugins.plaincredentials.impl.FileCredentialsImpl'))
           properties([
             parameters(parametersArr)
           ])
           utils.stage('Validate') {
             ...
           }
           utils.stage('Create') {
            withCredentials([file(credentialsId: params['GCP Credentials'], variable: 'GOOGLE_SERVICE_ACCOUNT_JSON_FILE')]) {
                def tfVars = tfHelper.buildParamsToTFVars()
                // use actual json file from credential store
                tfVars.credential_json.default = GOOGLE_SERVICE_ACCOUNT_JSON_FILE
                dir("${scriptLocation}/tfscrips/create") {
                    def tfBackendConfig = [
                        terraform: [
                            backend: [
                                gcs: [
                                    credentials : tfVars.credential_json.default,
                                    project : tfVars.project.default,
                                    bucket : 'yogeshlonkar-tf-create',
                                    prefix : '/state'
                                ]
                            ]
                        ]
                    ]
                    writeFile file: 'backend.tf.json', text: utils.jsonPrettyString(tfBackendConfig)
                    writeFile file: 'override.tf.json', text: tfHelper.overrideTFJsonString(tfVars)
                    sh "terraform init"
                    sh "terraform plan"
                    sh "terraform apply -auto-approve"
                    sh "terraform output -json > output.json"
                }
            }
        }
    } catch (e) {
      throw e
    }
}
```

## Generic Utilities
Below are general purpose utilities for Jenkins pipeline

### Pipeline Utility
[`PipelineUtils.groovy`](https://github.com/yogeshlonkar/awesome-jenkins-utils/blob/master/src/org/lonkar/jenkinsutils/PipelineUtils.groovy) helps avoid duplication, ease of pipeline stage manipulation and common steps. It can be used in Jenkinsfile as `def utils = new PipelineUtils(this)`, This utility uses ANSI colour codes while logging stage execution which can be disabled by passing second boolean argument `def utils = new PipelineUtils(this, true)`

#### Skippable Stage
Jenkins Scripted pipelines don't have clean syntax for stage skipping. Using `PipelineUtils.stage(name, [boolean])` stages can be skipped based on runtime variables. If the second argument is not given step always executes.

_Example_
```groovy
// IMPORTANT below 4 lines needs to be in Jenkinsfile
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
Requires [`jenkins-slack-plugin`](https://github.com/jenkinsci/slack-plugin) `PipelineUtils.slackIt(execute, config)` and `PipelineUtils.slackIt(config)` methods helps sending predefined format of message to slack. It supported `STARTED`, `SUCCESS`, `UNSTABLE`, `ABORTED`, `FAILED` and 'PROGRESS' Jenkins build statuses. First argument is boolean flag if true slack message is send. Second argument is optional config object which has following properties

**On Start and Success build status below message is shown in slack**
![Slack build success message](/yogeshlonkar/awesome-jenkins-utils/wiki/jenkins_slack_success.png)

**On Failed build below message is shown in slack**
![Slack build failed message](/yogeshlonkar/awesome-jenkins-utils/wiki/jenkins_slack_failed.png)
**Config object**
```groovy
def config = [
         buildStatus: ,// Optional String - expected values STARTED | SUCCESS | UNSTABLE | ABORTED | FAILURE | PROGRESS
         buildMessage: ,// Optional String to append header on slack message
         changeLogMessage: ,//Optional String for custom change log message to attach
         channel: //Optional String for @individual or #group, defaults to Jenkins global settings
         extraAttachements: optional array of attachment object reference https://api.slack.com/docs/interactive-message-field-guide#attachment_fields
];
```

_Example_
```groovy
// IMPORTANT below 4 lines needs to be in Jenkinsfile
@Library('ch-jenkins-library')
import org.lonkar.jenkinsutils.*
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
`PipelineUtils.workspaceRootPath()` and `PipelineUtils.workspaceScriptPath()` methods returns Workspaces of build usually `/var/lib/jenkins/jobs/JOB_NAME/workspace` and `/var/lib/jenkins/jobs/JOB_NAME/workspace@script`

#### Build Parameter Separators
Requires <a href="https://plugins.jenkins.io/parameter-separator">Parameter Separator</a> plugin which helps segregate build parameters on UI.

_Example_
```groovy
// IMPORTANT below 3 lines needs to be in Jenkinsfile
@Library('ch-jenkins-library')
import org.lonkar.jenkinsutils.*;
def utils = new PipelineUtils(this);

node {
    try {
        def parametersArr = []
        parametersArr.add(utils.successParamSeparator('------------- Build Image -------------'))
        parametersArr.add(string(name: 'Image Name', description: ''))
        parametersArr.add(string(name: 'Region', description: ''))
        parametersArr.add(utils.secondaryParamSeparator('------------- Build Options -------------'))
        parametersArr.add(string(name: 'Image tags', description: ''))
        parametersArr.add(utils.dangerParamSeparator('------------- Danger Zone -------------'))
        parametersArr.add(string(name: 'Delete Image Name', description: ''))
        parametersArr.add(booleanParam(name: 'Delete Confirm', description: ''))
        parametersArr.add(utils.infoParamSeparator('------------- Update Job Definition -------------'))
        parametersArr.add(booleanParam(name: 'Update Job script', description: 'Just Update Job script don\'t execute stages'))
        properties([
            parameters(parametersArr)
        ])
        utils.stage('Some Stage', !params['Update Job script']) {
            echo params['Image Name']
            echo params['Region']
            echo params['Image tags']
            echo params['Delete Image Name']
        }
    } catch(error) {
        throw e
    }
}
```
When above jobs is updated build parameters will look like below
![Build Parameter separator](/yogeshlonkar/awesome-jenkins-utils/wiki/parameter_separator.png)
You can also add your own custom separator by using `PipelineUtil.paramSeparator(sectionHeader, separatorStyle, sectionHeaderStyle)`

#### JSON Pretty String
`PipelineUtil.jsonPrettyString(arg)` Helps convert objects to `JSON` pretty `String`

_Example_
```groovy
def someObj = [ param1: 'YRL', param2: '0804' ]
def someArray = [ 'A', 'B', "C", 'D' ]
echo utils.jsonPrettyString(someObj)
/* will print below
{
    "param1": "YRL",
    "param2": "0804"
}
*/
echo utils.jsonPrettyString(someArray)
/** will print below
[
    "A",
    "B",
    "C",
    "D"
]
*/
```


#### Current Node/Agent Operating System & Architecture
Method `PipelineUtil.currentOS()` will return one of `darwin`, `freebsd`, `openbsd`, `solaris`, `linux`, `windows` strings based on current node/agent where stage is running.

`PipelineUtil.currentArchitecture()` for linux returns trimmed string output of `uname -m` except in case of x86_64 it returns `amd64` . In case of windows it returns `32` or `64` string.


#### Silent Bash
`PipelineUtil.silentBash(arg)` executes script with `#!/bin/bash -e` [shebang](https://en.wikipedia.org/wiki/Shebang_(Unix)). Arguments can be astring command or object similar to [sh-shell-script](https://jenkins.io/doc/pipeline/steps/workflow-durable-task-step/#sh-shell-script) argument


### Subnet Utility
[`SubnetUtils.groovy`](https://github.com/yogeshlonkar/awesome-jenkins-utils/blob/master/src/org/lonkar/jenkinsutils/SubnetUtils.groovy) provides instance of [`SubnetUtils.SubnetInfo`](https://commons.apache.org/proper/commons-net/apidocs/org/apache/commons/net/util/SubnetUtils.SubnetInfo.html) using given arguments

_Example_
```groovy
   def subnetCidrInfo = SubnetUtils.parse(param['Private Subnet'])
   if (subnetCidrInfo.getAllAddresses().toList().size() < 4096) {
      throw new IllegalArgumentException(
         new AnsiText()
         .fgRed().bold().a('Primary Subnet CIDR').boldOff()
         .a(' minimum 4096 address are required')
         .toString()
      )
   }
```

### ANSI Text
[`AnsiText.groovy`](https://github.com/yogeshlonkar/awesome-jenkins-utils/blob/master/src/org/lonkar/jenkinsutils/AnsiText.groovy) is helps generate [ANSI escape code](https://en.wikipedia.org/wiki/ANSI_escape_code) based strings for fancy logging. Requires [ansicolor-plugin](https://plugins.jenkins.io/ansicolor)

_Example_
```Groovy
groovy
// IMPORTANT below 3 lines needs to be in Jenkinsfile
@Library('ch-jenkins-library')
import org.lonkar.jenkinsutils.*;
node {
   stage('Print ANSI') {
      echo new AnsiText()
            .fgRed().bold().a('This text is bold').boldOff()
            .keepTabbed(1).newline()
            .a('tabbed, red and')
            .italicize()
            .a(' italicized')
            .italicizeOff().resetTab().newline()
            .reset().bgGreen()
            .a(' or with background green')
            .toString()
   }
}
```
The log of build will be as below
![Ansi Text Output](/yogeshlonkar/awesome-jenkins-utils/wiki/ansi_text_output.png)


## Constants
Strings, Arrays useful for providing choice option or validations

### Google cloud platform
[`GCP.groovy`](https://github.com/yogeshlonkar/awesome-jenkins-utils/blob/master/src/org/lonkar/jenkinsutils/constants/GCP.groovy) currently provides Regions, Zones, MachineTypes & K8sMasterVersions arrays which can be used for build parameter choices

_Example_
```groovy
@Library('ch-jenkins-library')
import org.lonkar.jenkinsutils.constants*

node {
     def parametersArr = []
     parametersArr.add(choice(name:'Region', description: 'Google cloud region to create cluster in', choices: GCP.Regions ))
     parametersArr.add(choice(name: NODE_TYPE, description: 'Machine type for k8s nodes', choices: GCP.MachineTypes, defaultValue: 'n1-standard-2' ))
      properties([
            parameters(parametersArr)
      ])
      ...
}
```