In this document you'll see steps to migrate from Spring Cloud Pipelines

# Breaking changes

## Folder structure

Jenkins job DSL related code was moved to `job-dsl`, setup for the demo went to `demo`. Contents for the Declarative Pipeline was moved under `declarative-pipeline`. Your seed jobs should reflect these changes. You can check the contents of `demo/seed/jenkins_pipeline.groovy` for example of proper seed job setup

## Environment variables changes

`TOOLS_REPOSITORY` -> `SCRIPTS_URL` 
`TOOLS_BRANCH` -> `SCRIPTS_BRANCH`

Introduction of:

`JENKINS_SCRIPTS_URL` and `JENKINS_SCRIPTS_BRANCH`