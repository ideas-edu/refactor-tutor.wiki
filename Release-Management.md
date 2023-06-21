
A Continuous Deployment (CD) pipeline will be used in order to ease the
releasing and deploying of the tutor. For this, two workflows have been
created: one that builds artifacts, and one that builds a docker image.
Before the build artifacts job runs, tests will be executed in order to
check if the system is still stable.

![](plantuml-images/5ebf243a40e1d25d02e5ffa8bd588255bff783ab.png)

In order to release a new version of the refactor tutor, only a [new
release has to be
tagged](https://github.com/ideas-edu/refactor-tutor/releases/new) on
github. It is important that the tag name for this (in the dropdown
choose tag, type in a new one to create a new tag) follows semantic
versioning in the following format: `v0.0.0`.

## Considerations for running in the cloud

When deploying the tutor using cloud infrastructure, the docker image
that is build can be used. Multiple online cloud service providers offer
the running of docker Containers:

- Amazon Web Services offers Amazon Elastic Compute Cloud
- Google Cloud Platform offers Google Kubernetes Engine
- Oracle Cloud Infrastructure offers Container Instances
