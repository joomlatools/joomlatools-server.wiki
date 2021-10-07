## What is Joomlatools Pages Server?

Pages Server is an application server  that is specially tailored for building and running [Joomlatools Pages](https://github.com/joomlatools/joomlatools-pages) sites and apps.  It’s both a local/remote development environment and a multi-site web server. You can run it locally using Docker Desktop, or remote using Gitpod, or deploy it on any cloud hosting that supports Docker images: [Fly.io](https://fly.io/), [Google App Engine](https://cloud.google.com/appengine), [Google Cloud Run](https://cloud.google.com/run), [Digital Ocean App Plaform](https://www.digitalocean.com/products/app-platform/), [AWS Fargate](https://aws.amazon.com/fargate/), ...

Pages Server provides a great starting point for building Joomlatools Pages applications using PHP and is supported on  macOS, Linux, and Windows (via WSL2).

## Why Joomlatools Pages Server?

For the rebuild of [Joomlatools.com](https://www.joomlatools.com) we wanted a better a hosting solution that adheres to the [12 Factor App methodology](https://12factor.net), something traditional hosting cannot provide for. To solve this we decided to create our own application server. Pages Server fully implements 12 Factor best practices and makes developing and deployment Pages sites truly frictionless!

## What problems does it solve?

All of them!? But to pick a few

- ... **FTP be gone**! Until now if you had an issue building with Pages the best approach was to setup your site on a webserver and provide FTP access so others could assist you. Pages Server makes this whole process as fluent as pushing a button ... you commit your code to your Github repo, and anyone with repo access can run and edit it either locally or on Gitpod.

- ... [todo]

## Contributing

Joomlatools Pages Server is an open source, community-driven project. Contributions are welcomed from everyone. We have [contributing guidelines](https://github.com/joomlatools/joomlatools-pages-server/wiki/Community#ways-to-contribute) to help you get started.


## Contributors

See the list of [contributors](https://github.com/joomlatools/joomlatools-pages-server/contributors). Get your own name in the list and earn eternal fame!

## License

The [software](https://github.com/joomlatools/joomlatools-pages) _free as in freedom_ open-source software licensed under the [AGPLv3 license](LICENSE.txt). The [documentation](https://github.com/joomlatools/joomlatools-pages/wiki) is  licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc/4.0/">Creative Commons Attribution-NonCommercial 4.0 International License</a>.