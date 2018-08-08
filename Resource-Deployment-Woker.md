# what is a resource
Generally speaking a resource can be anything ranging from Web server to a data storage or a database or even a Hadoop process. Within the scope of this demo, I would use a Google app engine web server as a resource.

# deployment scripts
Deployment scripts are nothing but bash scripts. I decide to use bash script rather than a platform specific DSL or API for three reasons:
1. Bash script is the common language for DevOps
1. Bash script is versatile
1. By script is supported out of the box by any Linux-based platform

By using bash script the deployment process can be externalized, extended and audited properly. In this demo the bash script is simply to generate a web server descriptor, invoke the Google cloud API to deploy a Web server on Google app engine. The same pattern and be applied to deploy EC2 instances to AWS or droplet to Digital Ocean  or some Windows instances on Azure platform without changing application code.

# Long running task
Resource deployment is always a long running pass and exceeds the timeout of a HTP request response cycle. Therefore a queue-based task handling is employed, in this case RabbitMQ. After a resource is persisted, the application launches a task which eventually deploys a new Google appengine service. Generally a task will take than five minutes. A web client may periodically check the status of the resource to see whether it has been deployed.