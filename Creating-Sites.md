Joomlatools Server offers a complete configurable multi-site environment. Unlike traditional hosting Joomlatools Server gives you complete control, you are not limited to per directory `.htaccess` Apache configuration, instead you can configure the Apache configuration for each site, setup vhosts and rewrite rules as you require. 

## Single Site

By default, Joomlatools Server starts with a single site located at `[APP_ROOT]/sites/default` Inside this directory is a fairly typical Pages install - and after running Joomlatools Server, there is a 'Hello World' setup at `[APP_ROOT]/sites/default/pages/index.html.php`

> [APP_ROOT] refers to the Apache root directory and depends on the context Pages Server is run in. By default APP_ROOT is `/var/www` while on Gitpod it's `/workspace/joomlatools-server`

The default site is configured as the default vhost. It is catching every request to port `8080` or `8443`. If not other vhosts are defined the default site will be used for any request. 

> A default vhost never serves a request that was sent to an address/port that is used for name-based vhosts. If the request contained an unknown or no Host: header it is always served from the primary name-based vhost (the vhost for that address/port appearing first in the configuration file).

````
<VirtualHost *:8080>
    Use vhost default
</VirtualHost>
````

From here you can build out a typical single Pages site, and you don't need to worry about configuring a specific vhost for your domain.

## Multi site

With a bit of tweaking however, you can set up multiple sites within the `[APP_ROOT]/sites/` directory, and run a true multi-site server.

### Apache Configuration

The Apache configuration for each site is loaded automatically from `[APP_ROOT]/sites/[sitename]/config/apache/server.conf` file. This file is included by Apache acts as the configuration entrypoint. Please note that directives in the `server.conf` configuration file may apply to the entire server, you can thus also override server configuration. 

To make configuration of a site easier Joomlatools Server provides a number of Apache [macros](https://github.com/joomlatools/joomlatools-server/tree/master/config/apache/macros) which contain default Apache directives specifically tailored to Pages. 

#### 1. vhost

The [vhost macro](https://github.com/joomlatools/joomlatools-server/blob/master/config/apache/macros/vhost.conf) makes setting up a vhost very easy.

You can further fine-tune the vhost specific directives by adding your own `[APP_ROOT]/sites/[sitename]/config/apache/vhost.conf` file. For example to include additional `<Location></Location>` sections

#### 2. site

The [site macro](https://github.com/joomlatools/joomlatools-server/blob/master/config/apache/macros/site.conf) provides all the necessary rewrite rules to make a site work. 

You can further fine-tune the site specific directives by adding your own `[APP_ROOT]/sites/[sitename]/config/apache/directory.conf` file. For example to include additional `RewriteRule` directives. 

### An Example Site

Putting it all together, let's add a site called `www.example.com`. 

#### Add the site directory

First we add a new site directory, `[APP_ROOT]/sites/www.example.com`, a good standard is to use the hostname as the name for the directory. This is not required you can use any directory name you like.  

#### Add the server.conf

Next we add the `server.conf` file, `[APP_ROOT]/sites/www.example.com/config/apache/server.conf` which will be loaded by Apache and we setup the vhost. Setting up the vhost is very easy using the `vhost` macro, all we need is the following directive: 

````
<VirtualHost *:8080>
   Use vhost  www.example.com
   ServerName www.example.com
</VirtualHost>
````

The `Use vhost [sitename]` contains the name of the directory we created for the site, while `ServerName [hostname]` contains the actual hostname. In our example both are the same.

#### Add the vhost.conf

Finally we add the `vhost.conf` file, `[APP_ROOT]/sites/www.example.com/config/apache/vhost.conf`, we only need to include the 'site' macro here:

```
Use site
```

#### Add the directory.conf (optional)

Adding a `directory.conf` file, `[APP_ROOT]/sites/www.example.com/config/apache/directory.conf` is optional. Here you can include additional `RewriteRules` for your site. 

## About sections

Apache configuration directives in the various configuration files may apply to the entire server, or they may be restricted to apply only to particular directories, files, hosts, or URLs. Apache provides various section containers to change the scope of other configuration directives.

In Joomlatools server the naming of a sites `*.conf` files follows the name and scope of the different containers. This means that:

- `server.conf` can contain directives that apply to the whole server scope.
- `vhost.conf` can contain directives that apply to vhost scope
- `directory.conf` can contain directives that apply to directory scope.

For more info: http://httpd.apache.org/docs/current/sections.html

## About .htaccess

The use of `.htaccess`is disabled completely by default through the `AllowOverride None` directive. While you can re-enable this, its not recommended to do so. 

In general, you should only use .htaccess files when you don't have access to the main server configuration file. There is, for example, a common misconception that user authentication should always be done in .htaccess files, and, in more recent years, another misconception that mod_rewrite directives must go in .htaccess files. This is simply not the case. You can put user authentication configurations in the main server configuration, and this is, in fact, the preferred way to do things. Likewise, mod_rewrite directives work better, in many respects, in the main server configuration.

.htaccess files should be used in a case where the content providers need to make configuration changes to the server on a per-directory basis, but do not have root access on the server system. In the event that the server administrator is not willing to make frequent configuration changes, it might be desirable to permit individual users to make these changes in .htaccess files for themselves. This is particularly true, for example, in cases where ISPs are hosting multiple user sites on a single machine, and want their users to be able to alter their configuration.

For more info: https://httpd.apache.org/docs/2.4/howto/htaccess.html








