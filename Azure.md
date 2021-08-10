
# Azure

ViEWS 3 leverages services running in a cloud for several things. The chosen
cloud provider for ViEWS 3 is Azure. Since access to cloud resources is
private, services (and maintainers) must _authenticate_ to Azure when running,
inspecting, maintaining and updating the system. This is done through a given
identity called a 
[service principal](https://docs.microsoft.com/en-us/azure/active-directory/develop/app-objects-and-service-principals),
which can be thought of as ViEWS 3's "user identity" in the PRIO Azure cloud.

There are three main things provided to ViEWS 3 from Azure: Cache storage,
secure storage and retrieval of secrets and configuration settings, and a
container image registry. Cache is mainly done by the 
[Job Manager](https://github.com/prio-data/views_job_manager) and 
[Router](https://github.com/prio-data/views_router) services, 
while secret and appconfig is used by most services in the system. Image
registry is used when storing and retrieving container images, by a
maintainer.

<img src="img/azure.jpg" alt="ViEWS and Azure" height=400 width=400>
