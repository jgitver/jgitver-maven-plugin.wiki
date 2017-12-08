## Automate maven builds using Jenkins and gitbucket

This setup demo a full automation setup using nginx, gitbucket, Jenkins, Pipeline multibranch, Github branch source, webhooks and build statuses.

In this setup the goal is to:
- fire a build for each commit, on every branch or on any PR
- have different project versions per branch and PR
- to have build statuses set on git commits

## Environnement

All the setup below is provided as an example, adapt with recent versions and with your platform.  
I built this setup on windows 10.

The services will be availabe at:
- __jenkins__: http://jenkins.my.pc
- __gitbucket__: http://gitbucket.my.pc

### hosts

We will fake DNS names for gitbucket & jenkins services.
Edit your `hosts` file, mine is under `C:\Windows\System32\drivers\etc`, add entries for the 2 services

````
127.0.0.1 jenkins.my.pc
127.0.0.1 gitbucket.my.pc
````

### nginx

We will serve both services on port 80 using the server names defined above. For that we will a [nginx](https://www.nginx.com) reverse proxy.

Having a [nginx-1.12.1](https://www.nginx.com) running instance, mine is installed under `D:\dev\tools\web\nginx\nginx-1.12.1`

Create `NGINX_HOME\conf\ci.conf` file.

````
server {
    listen 80;
    server_name jenkins.my.pc;
     
    location / {
 
      proxy_set_header        Host $host:$server_port;
      proxy_set_header        X-Real-IP $remote_addr;
      proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header        X-Forwarded-Proto $scheme;
 
      # Fix the "It appears that your reverse proxy set up is broken" error.
      proxy_pass          http://127.0.0.1:8090;
      proxy_connect_timeout   150;
      proxy_send_timeout      100;
      proxy_read_timeout      100;
  
      # Required for new HTTP-based CLI
      proxy_http_version 1.1;
      proxy_request_buffering off;
    }
}
  
server {
    listen 80;
    server_name gitbucket.my.pc;

    location / {
        proxy_pass              http://127.0.0.1:8080;
        proxy_set_header        Host $host;
        proxy_set_header        X-Real-IP $remote_addr;
        proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_connect_timeout   150;
        proxy_send_timeout      100;
        proxy_read_timeout      100;
        proxy_buffers           4 32k;
        client_max_body_size    500m; # Big number is we can post big commits.
        client_body_buffer_size 128k;
    }
}
````
edit `NGINX_HOME\conf\nginx.conf`, add an `include` to above file.

````nginx.conf
...
http {
   ...
   # Include CI specific setup for gitbucket & jenkins
   # put the include INSIDE the http tag
   include "D:/dev/tools/web/nginx/nginx-1.12.1/conf/ci.conf";
}
...
````

Restart/reload nginx: `nginx -s reload`

### gitbucket

Here we will use a default installation of [gitbucket](https://github.com/gitbucket/gitbucket) using version [4.18](https://github.com/gitbucket/gitbucket/releases/tag/4.18.0).

Download gitbucket.war from [4.18](https://github.com/gitbucket/gitbucket/releases/download/4.18.0/gitbucket.war) release.
- start gitbucket: `java -jar gitbucket.war`
- navigate to http://gitbucket.my.pc/
- connect using `root/root`, then create users:
  - _ci/ci_: an administrator, will be used from jenkins
  - _john/j_: a simple user
  - _bill/b_: another simple user

### jenkins

Download Jenkins and run it using `java -jar jenkins.war --httpPort=8090`

I personally skipped default installation and then manually added:
- GitHub Branch Source Plugin 2.3.1
- Pipeline: Basic Steps 2.6
- Pipeline: Model API 1.2.5
- Pipeline: Multibranch with defaults 1.1
- Pipeline: Nodes and Processes 2.17
- Pipeline: Shared Groovy Libraries 2.9
- Pipeline: Stage Step 2.3

Configure jenkins:

__Manage Jenkins > Configuration__
- Jenkins url: http://jenkins.my.pc/
- Add a Github Enterprise Server:
  - __API endpoint__: `http://gitbucket.my.pc/api/v3`
  - __Name__: `Gitbucket local`
![jenkins configuration](images/jenkins-gitbucket/jenkins-configuration.jpg)

__Manage Jenkins > Global Tool Configuration__
- Add a git installation, point it to git.exe on your disk. A recent version of git.exe is required, because git.exe will have to follow http redirections ; my version is `2.14.2.windows.2`
- Add a JDK 1.8 installation, name it `JDK 1.8`
- Add a Maven 3.3.x installation, name it `Maven 3.3.x`
![jenkins tools configuration](images/jenkins-gitbucket/jenkins-global-tools.jpg)

## Setup

We will use the project [demo-ci-jgitver-maven-plugin](https://github.com/jgitver/demo-ci-jgitver-maven-plugin).

### Gitbucket project creation and setup

Create placeholder project in `John` gitbucket space.

- Connect as `john/j`
- Create placeholder repository, call it `demo-ci`
![project creation step 1](images/jenkins-gitbucket/john-project-creation-1.jpg)
![project creation step 2](images/jenkins-gitbucket/john-project-creation-2.jpg)
- checkout github project and push it to john space
````
git clone https://github.com/jgitver/demo-ci-jgitver-maven-plugin.git demo-ci
cd demo-ci
git push http://john:j@gitbucket.my.pc/git/john/demo-ci.git
````
- Go to gitbucket project [settings page](http://gitbucket.my.pc/john/demo-ci/settings/hooks), choose "Service Hooks" tab
- Add a webhook to `http://jenkins.my.pc/github-webhook/`, select "Pull Request" & "Push" events
![webhook creation](images/jenkins-gitbucket/john-project-webhook.jpg)

### Jenkins project setup

- Navigate to jenkins: http://jenkins.my.pc
- Create a new Job _"demo-ci"_ as a _"Multibranch Pipeline"_

![create job step 1](images/jenkins-gitbucket/create-job-step-1.jpg)
- Add a github branch source

![create job step 2](images/jenkins-gitbucket/create-job-step-2.jpg)
- Choose "Gitbucket local" server
- Add Username with password credentials for "ci" user

![create job step 3](images/jenkins-gitbucket/create-job-step-3.jpg)
- Enter "john" as owner
- choose "demo-ci" as repository
![create job step 4](images/jenkins-gitbucket/create-job-step-4.jpg)

In order to have jgitver correctly naming versions for branches and pr, few additional behaviors are required for the git source

- Add a "filter by name" behavior

![create job step 5](images/jenkins-gitbucket/create-job-step-5.jpg)
- enter `**` as include filter
- Add a "Check out to matching local branch" behavior

![create job step 6](images/jenkins-gitbucket/create-job-step-6.jpg)

Configuration should be

![create job step 7](images/jenkins-gitbucket/create-job-step-7.jpg)

- Click save, _et voilà_ ! Jenkins discovered the master branch and fired a build for it.

### Playing with branches

Now as John, create a branch 'br', make a small change (in README.md for example) and commit.

Automatically, Jenkins (via the webhook) will be notified of the commit and will build the 'br' branch.

![br branch build](images/jenkins-gitbucket/jenkins-branch-br.jpg)

By looking at the build [result](http://jenkins.my.pc/job/demo-ci/job/br/1/console) for the `br` branch, you will see that jgitver correctly calculated the project version.

![br branch jgitver build](images/jenkins-gitbucket/jenkins-branch-br-jgitver-build.jpg)

### Handling Pull-Requests

As Bill, in gitbucket, fork John repository.

Do a small change and commit (here we added a LICENSE file).

![bill fork](images/jenkins-gitbucket/bill-fork.jpg)

Go to "Pull Request" menu, and create a "Pull Request"

![bill PR](images/jenkins-gitbucket/bill-pr.jpg)

In John view the PR appeared

![john PR](images/jenkins-gitbucket/john-pr.jpg)

Jenkins should have been informed of the PR, and should have built a version for it.

![jenkins PR](images/jenkins-gitbucket/jenkins-pr-build.jpg)

jgitver should have named it accordingly

![jenkins PR](images/jenkins-gitbucket/jenkins-pr-build-jgitver.jpg)

### Disclaimer

with above versions of both Jenkins _(and its plugins)_ & gitbucket, Pull Requests are not built automatically.
The webhook notification is sent, received by Jenkins **BUT** it does not trigger a build.

As a workaround until it is fixed, one can configure the project in Jenkins to be scanned periodically.

![periodic build](images/jenkins-gitbucket/build-periodically.jpg)
