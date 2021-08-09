
# ViEWS 3 Fundamentals

This article covers views 3 core concepts, for both overarching design and
implementation. It acts as a guide and reference for views maintainers and
administrators.

The following content is intended as a starting point, not as a complete guide.
While working with and using these technologies, you are encouraged to seek out
books and tutorials. Links are provided to guide the reader towards good
learning resources.

## Technologies

### Docker

[Docker](https://en.wikipedia.org/wiki/Docker_(software))
is the core technology to grasp for maintainers of ViEWS 3. All ViEWS 3
services use Docker to facilitate predictable deployments, providing a 1:1
dev-prod equivalence with complete portability.

For administrators, Docker is the tool used to spin up ViEWS 3 on a server,
either locally for development, or on a production server. It is important to
understand Docker image management through Docker registries, and to understand
how to manage running Docker containers for monitoring. 

For maintainers, it is important to be quite familiar with docker. Maintainers
should understand how to write Dockerfiles and build Docker images.

While Docker can be a bit difficult to understand at first, it will become your
favorite tool once you've become used to its quirks! As an added bonus, Docker
is the best (and only?) way to ensure complete reproducibility of computational
processes, so you might also consider using Docker for your next paper
replication material (for an example, see
[this repo](https://github.com/peder2911/vdem_rnr)).

### uvicorn 

ViEWS 3 is a collection of (mostly) 
[ASGI](https://en.wikipedia.org/wiki/Web_Server_Gateway_Interface)
Apps. ASGI is a calling convention for running servers written in Python, which
extends its predecessor WSGI with support for asyncronous handling of requests
(which makes it fast).  The ASGI implementation, or web server, used by ViEWS 3
for running python services is called
[uvicorn](https://www.uvicorn.org/).

While deep knowledge of uvicorn is not necessary for ViEWS 3 maintenance,
maintainers should be familiar with its configuration options, which are shown
in the above link. For the purposes of remaining 
[DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself),
all ViEWS 3 uvicorn-driven apps have a common configuration scheme defined in the 
[uvicorn_deployment](https://github.com/prio-data/uvicorn_deployment)
repository, in which a parent Docker image is defined from which all
uvicorn-based services should inherit.

## Architecture

ViEWS 3 has a 
[service-oriented architecture](https://en.wikipedia.org/wiki/Service-oriented_architecture).
Each reasonably delineable functionality-domain is served by a discrete
service. For ViEWS 3, a service is defined as a docker container running a
web-server process, for example uvicorn. 
