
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
while secret and appconfig is used by most services in the system. 

Azure Container Registry (ACR) is used when storing and retrieving container
_images_ (not _containers_, confusingly). Think of it as a place where
"compiled" versions of the services are stored. For more about how Docker
works, see [this article](Technologies#docker).

<img src="img/azure.jpg" alt="ViEWS and Azure" height=400 width=400>

Authenticating to Azure is done in two ways. Services authenticate by setting
three environment variables: `AZURE_TENANT_ID`, `AZURE_CLIENT_ID` and
`AZURE_CLIENT_SECRET`. With these values set, the Python client libraries used
by services use them to authenticate, gaining the proper credentials to do
work.

The authentication values, which you'll need to set in your environment to run
the following commands, are confidential. If you want to run the system
locally, talk to an administrator to get credentials.

Authenticating to the Azure Container Registry with Docker is done using the
same values, but using the docker CLI. After also setting the `ACR_HOSTNAME`,
the command is:

```
docker login $ACR_HOSTNAME --username $AZURE_CLIENT_ID --password $AZURE_CLIENT_SECRET
```

Now Docker is logged in to the ACR, which means that you can retrieve the
images you need to run the ViEWS 3 services. Try running this line to check you
login:

```
docker pull $ACR_HOSTNAME/uvicorn-deployment
```
