
# Views schema

Views 3 consists of many packages, services and tools communicating. To make
this process more predictable, there is a library of data types called
`views-schema`. This library mostly contains
[Pydantic](https://pydantic-docs.helpmanual.io/) models. Pydantic is a package
that provides validation and serialization, as well as tight integration with
FastAPI which is used throughout the views 3 backend.

The package can be found [here](https://github.com/prio-data/views_schema), or
simply installed using `pip install views-schema`.
