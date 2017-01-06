## Prerequisites

Considering you have a working Jenkins environment correctly setup with:

- maven > 3.3.x
- Folders, Git & Pipeline plugins installed (with their respective dependencies)

## Multibranch pipeline for jgitver

Then you can create on your jenkins instance a multibranch pipeline job that will automatically make use of jgitver

- Multibranch pipeline job creation

![job creation](images/jenkins/demo-ci-jgitver-maven-plugin-job-creation-1.jpg)

- Set git source to demo project: https://github.com/jgitver/demo-ci-jgitver-maven-plugin

__!!! WARNING !!!__ set the additional behavior as shown so that branches are checkout instead of SHA1 git commitID

![git source of project](images/jenkins/demo-ci-jgitver-maven-plugin-job-creation-2.jpg)

- set job definition by _Jenkinsfile_ and save

![job definition](images/jenkins/demo-ci-jgitver-maven-plugin-job-creation-3.jpg)

- jenkins indexes existing branches

![job definition](images/jenkins/demo-ci-jgitver-maven-plugin-job-creation-4.jpg)

- you're done

![job definition](images/jenkins/demo-ci-jgitver-maven-plugin-job-creation-5.jpg)

## Advantages/drawbacks
:+1:
- easy to setup
- build every branch

:-1:
- does not build PR
- tags are not built automatically
