By default, Pages Server starts with a single site located at /pages-server/sites/default

Inside this directory is a fairly typical Pages install - and after running Pages Server, there is a 'Hello World' setup at /pages-server/sites/default/pages/index.html.php

From here you can build out a typical single Pages site.

With a bit of tweaking however, you can set up multiple sites within the /pages-server/sites/ directory, and run a true multi-site server.

## Main Apache Conf

There are two main components to setting up multiple sites;

1. The main entry point for Apache's server configuration: [link](https://github.com/joomlatools/joomlatools-pages-server/blob/master/config/apache/macros/vhost.conf)
2. The individual site's Apache configuration

The vhost macro run by the main entry point does most of the heavy lifting.

It loads: IncludeOptional ${APP_ROOT}/sites/$sitename/config/apache/vhost.conf

You can define further rules for the vhost, where the name of the file is actually the section scope in Apache

server => server scope
vhost => vhost scope
directory => directory scope

## Site Apache Conf

Each individual site has their own conf file located at sites/[site-directory]/config/apache/server.conf

The contents of that file are very straightforward:

```
<VirtualHost *:8080>
    Use vhost default
</VirtualHost>

#<VirtualHost *:8443>
#    Use vhost default
#    Use ssl default
#</VirtualHost>
```

You can also setup a fully custom Apache conf for each site.



