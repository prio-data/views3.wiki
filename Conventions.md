
# Views 3 development conventions

The strongest convention followed by the Views3 project is that everything
should, as far as it is practically possible, be versioned according to the
[semver versioning scheme](https://semver.org/). This makes rollback, and
managing compatibility, much easier.

Most data types passed through the Views 3 tools and libraries are described in
the [views-schema](Schema) package, which should be used wherever relevant.
