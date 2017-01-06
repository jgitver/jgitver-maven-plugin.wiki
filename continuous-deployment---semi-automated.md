## Continuous deployment using jenkins & multibranch pipeline

One possible solution to start auto-deploying your project is _just_ to use `mvn deploy` instead of `mvn install`.

Starting from the [Jenkinsfile](https://github.com/jgitver/demo-ci-jgitver-maven-plugin/blob/master/Jenkinsfile) in the demo project, replace the `stage('Local installation')` part with

```
stage('Deployment')
if (isUnix()) {
    sh "${mvnHome}/bin/mvn -DskipTests deploy"
} else {
    bat "${mvnHome}\\bin\\mvn -DskipTests deploy"
}
```

This first change will automatically deploy all commits on all your project' branches if you setup a job like explained in the [jenkins-integration-multibranch-pipeline](https://github.com/jgitver/jgitver-maven-plugin/wiki/jenkins-integration-multibranch-pipeline).

## How to release the project?

Using this simple setup, it is possible to deploy released version of your project using few steps.

If we consider that we release only on the `master` branch of the project _(like all [jgitver projects](https://github.com/jgitver))_ then using the above setup you are only few steps away a semi automatic deployment.

Once your are satisfied of a commit on the master branch _(probably after a FF merge from a topic branch)_:

- tag the HEAD of master: `git tag -a -m "this is release X.Y.Z" X.Y.Z`
- push the tag to your remote: `git push --follow-tags origin master`
- force a build of the master branch:
    - by issuing a POST on [http://localhost:8080/job/demo-ci-jgitver-maven-plugin/job/master/build](http://localhost:8080/job/demo-ci-jgitver-maven-plugin/job/master/build) (replace with your URL)
    - or by manualy clicking the _launch build_ button on your job  
    ![job creation](images/jenkins/demo-ci-jgitver-maven-plugin-deployment-1.jpg)

    any of the above will make a build of the _master_ branch on which the annotated tag `X.Y.Z` is set, and thus will lead in a build/deployment of your project version `X.Y.Z`

## Advantages/drawbacks
:+1:
- easy to setup
- keeps the git history clean

:-1:
- some manual steps
