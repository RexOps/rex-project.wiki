# Tomcat Deployment

To deploy an application into a Tomcat container you need to do the following steps.

## Installing Tomcat

To test the deployment you can just download the current tomcat binary from the tomcat webpage and extract it into a folder: _/srv/{some_project_name}/tomcat/instance01_. After this you have to edit the file _conf/tomcat-users.xml_ and add a user which is allowed to connect to tomcat manager and do deployments.

## Create a directory and adding a Rexfile and a meta.yml file.

The _meta.yml_ file.

```yaml
Name: MyDeployment
Description: My Tomcat Deployment
Require:
  Project:
    git: https://github.com/RexOps/rex-project.git
    branch: master
  Application:
    git: https://github.com/RexOps/rex-application.git
    branch: master
PerlRequire:
  - Rex::Apache::Deploy
```

The _Rexfile_.
```perl
use Rex -feature => ['1.3'];

use Project;
use Application::Tomcat;

task "rollout", group => "servers", sub {
  my $project     = Project->new;
  my $application = $project->application;
  my $instance    = $application->get_deployable_instance;

  $instance->deploy_app("myapp.war" => "/myapp");
  $instance->restart;
};
```
## Configure the application

If you need to upload some configuration files for the application you can create the folder _conf_ and add the following line before (or after) the *deploy_app* method call. The *configure_app* method will upload all files (not recursive) inside the _conf_ folder to the server. In this special case (Tomcat application) it will upload the files into the _conf/myapp_ directory of your Tomcat instance.

```perl
task "rollout", group => "servers", sub {
  my $project     = Project->new;
  my $application = $project->application;
  my $instance    = $application->get_deployable_instance;

  $instance->configure_app("conf" => "myapp");   # upload local 'conf' to 
                                                 # remote 'conf/myapp' folder of 
                                                 # the tomcat instance
  $instance->deploy_app("myapp.war" => "/myapp");
  $instance->restart;
};
```


