## Installation

### Getting the code

First you need to install the source code on your local machine or create a new Git repo (in case you want to use Gitpod). 

#### Via Download

The easiest way to get the code is to just download it. Click the `code` button and select `Download Zip` or use the following terminal command:

```
curl https://github.com/joomlatools/joomlatools-server/archive/refs/heads/master.tar.gz | tar -xz
```

#### Via Composer

You may also download Joomlatools Server by issuing the [Composer](https://getcomposer.org/) `create-project` command in your terminal:

```
composer create-project joomlatools/joomlatools-server [directory] --stability dev
```

For more info: https://getcomposer.org/doc/03-cli.md#create-project

#### Via Clone

You can also **clone** the repository using Git by issueing the following command in your terminal: 

```
git clone https://github.com/joomlatools/joomlatools-server
```

For more info: https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository


#### Via Fork

Finally you can also **fork** the repository through Github, this can only be done through the Github user interface. For mor information: https://docs.github.com/en/get-started/quickstart/fork-a-repo#fork-an-example-repository

## Development options

Once you have the code the approach you take will depend on what you're trying to achieve at the time:

* Local development? Go with Docker & your own IDE
* Deploying live? Go with the above + Fly.io
* Need help? Use Gitpod

There are other scenarios of course, and provided you can work with a Docker image, it's likely to work.


## Developing locally

To develop locally, you will need:

1. [Docker Desktop](https://www.docker.com/products/docker-desktop)
2. Composer installed globally
3. A local installation of this repo via one of the methods above
4. Your own IDE
5. Access to a CLI

Once you've completed steps 1 & 2 above, add the local instance to your IDE, then navigate to the root directory of your installation via the CLI.

In the CLI, execute following command:

```
docker compose up
```

Then go to http://localhost:8080 in a browser and you should see the `Hello World!` greeting.

You're now setup for local development. 

**IMPORTANT**: If you pull any changes from the main Joomlatools Server repo, you will need to execute this command in the CLI:

```
docker compose down --rmi all
```

Before executing `docker compose up` to restart the local server.

You may want to also setup a local domain by editing your system hosts file and the vhost.conf of your Pages site, in addition to setting up SSL. ***NEED INSTRUCTIONS ADDED FOR THIS***

NOTE: With Joomlatools Server, the cache directory now resides at /volume/[site]/cache - you may need to periodically delete the contents of this directory to see changes made to your local project.

## Deploying to Fly.io
Fly.io is a hosting service run on Docker images. It enables you to launch a new server directly from a Docker image.

If you've been using the local development method, it's fairly straightforward to get started with Fly.

For this you'll need an [account with Fly.io](https://fly.io) and access to the CLI.

### Installing & Deploying Fly

Almost all Fly actions are performed in the CLI, via their own utility called 'flyctl'.

1. Install fly on MacOs, Linux, or Windows via [one of the methods detailed here.](https://fly.io/docs/getting-started/installing-flyctl/)
2. If you already have a Fly account, use `flyctl auth login` in the CLI to login to fly. [Details](https://fly.io/docs/getting-started/login-to-fly/).
3. If you're not already in the root directory of your Joomlatools Server, navigate there, then run `flyctl deploy'

This will begin the process of building and deploying the Joomlatools Server on fly.io - depending on the size, it may take around 10 minutes or more.

Once complete, you can then run `flyctl open` to view the app in the browser.

Congrats, all the development work you've done locally is now visible at the URL opened by Fly. You can also view the App's status in the Fly.io dashboard in the browser.

It's recommended you [read the fly.io documentation](https://fly.io/docs/) - it's very clear, thorough and will help you get up and running in minutes.

Conceptually, it's worth noting that using Fly in unlike the traditional development process, where you push all small changes to the server via FTP in increments, often in fairly quick succession.

Because Fly needs a complete rebuild for every deployment, that method isn't particularly efficient. You're almost certainly better off with a local environment for development, regularly pushing major changes through the day.


## Using Gitpod IDE

[Gitpod](https://www.gitpod.io/) provides a super simple way to develop with Joomlatools Server using [VSCode](https://code.visualstudio.com/), straight from the browser. To get started make sure you have a clone or fork this repo, Gitpod offers support for  [GitHub](https://github.com/), [GitLab](https://gitlab.com) or [Bitbucket](https://bitbucket.org/) and either:

1. Install the [Gitpod Chrome or Firefox extension](https://www.gitpod.io/docs/browser-extension/) and click the `Gitpod` button in the toolbar.
2. Go to `http://gitpod.io#[my-repo-url-goes-here]`

You can find all the documentation for Gitpod here: [https://www.gitpod.io/docs/](https://www.gitpod.io/docs/)

**Gitpod Demo**: If you want to give this repo a spin in Gitpod, just click this button and off you go. 

[![Open in Gitpod](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io/#https://github.com/joomlatools/joomlatools-server)

This is probably not an ideal environment for pure development.

It is however the absolute best method to get support for problems with Joomlatools Server, for two reasons:

1. You can quickly and easily test your issue on a fresh instance of Joomlatools Server
2. You can quickly publish that test to Gitpod and share it with other users/developers to get help