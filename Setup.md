Welcome! We're excited that you are interested in checking out this project and maybe hacking on it. That's great! ✨

If you're looking to get set up, please follow these instructions for getting a local development environment up and running. By the end of this you should be able to run this app successfully. If not, please feel free to create an issue to bring our attention to anything missing.


## Mac Setup

For this setup, please use the most recent version of OS X. If something doesn't work for you, or you'd just like to know more about a particular step, feel free to ask a developer (via slack).

1. Install the command line tools

    ```shell
    xcode-select --install # and follow the prompts
    ```

1. Install [Homebrew](http://mxcl.github.com/homebrew/).

    ```shell
    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    ```

1. Install [git](http://git-scm.com/).

    ```shell
    brew install git
    ```

1. Install [chruby](https://github.com/postmodern/chruby).

    ```shell
    brew install chruby
    echo 'source /usr/local/opt/chruby/share/chruby/chruby.sh' >> ~/.bash_profile
    ```

1. Install [ruby-build](https://github.com/sstephenson/ruby-build).

    ```shell
    brew install ruby-build
    ```

1. Install ruby 2.5.7

    ```shell
    ruby-build 2.5.7 ~/.rubies/ruby-2.5.7
    ```

1. Install rbenv

   ```shell 
   brew install rbenv
   rbenv install 2.5.7
   ```

1. Set ruby version to 2.5.7

    ```shell
    rbenv global 2.5.7
    ```

1. Install Bundler. Do not use sudo here. If stuck, ask a developer in slack.

    ```shell
    gem install bundler
    ```

1. Install Rails, if you don't have it already.
    ```shell
    gem install rails
    ```

1. Install the Heroku Toolbelt
    ```shell
    brew install heroku
    ```

1. Install ImageMagick for image processing.
    ```shell
    brew install ImageMagick
    ```

1. Reload your shell.

    ```shell
    source ~/.bash_profile
    ```

1. Install node

    ```shell
    brew install node
    ```

##### Postgres Setup
1. Install [Postgres](http://www.postgresql.org/).

    ```shell
    brew install postgresql
    ```

1. Start postgres on boot:

    ```shell
    ln -sfv /usr/local/opt/postgresql/*.plist ~/Library/LaunchAgents
    launchctl load ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist
    ```

1. To start the server:

    ```shell
    pg_ctl -D /usr/local/var/postgres -l logfile start
    ```

1. Initialize a postgres database

    ```shell
    initdb /usr/local/var/postgres -E utf8
    ```

1. Create a postgres user.

    ```shell
    createuser --superuser jelly
    ```

1. Create jelly development database:

    ```shell
    createdb -U jelly jelly_development
    ```

1. Install the Postgres gem with architecture flags enabled.

    ```shell
    env ARCHFLAGS="-arch x86_64" gem install pg
    ```

1. Install Puma gem w/ openssl options.

    ```shell
    brew install openssl
    brew link --force openssl
    gem install puma -- --with-cppflags=-I/usr/local/opt/openssl/include
    ```

1. (optional) Install [ElasticSearch](https://github.com/experiment/experiment-prod/wiki/Running-elasticsearch-locally).

If you're on a fresh install, install java with 

```shell
brew cask install caskroom/versions/java8
```

And then put elasticsearch somewhere where you want it, e.g. home directory or your /usr/bin
```shell
curl -L -O https://download.elastic.co/elasticsearch/elasticsearch/elasticsearch-2.4.6.tar.gz
tar -xvf elasticsearch-2.4.6.tar.gz
```

##### Redis Setup

1. Install [redis](http://redis.io/)

    ```shell
    brew install redis
    ```

1. Start redis on boot:

    ```shell
    ln -sfv /usr/local/opt/redis/*.plist ~/Library/LaunchAgents
    launchctl load ~/Library/LaunchAgents/homebrew.mxcl.redis.plist
    ```

For environment variables, go ahead and add placeholders in your dotfiles.

## Jelly Poster Setup

1. [Add your SSH-Keys to Github](https://help.github.com/articles/generating-ssh-keys) if you haven't already.

1. Clone the Jellyposter project.

    ```shell
    git clone git@github.com:jellypbc/jellyposter.git
    ```

1. Go to the jellyposter project directory.

    ```shell
    cd jellyposter
    ```

1. Install gems.

    ```shell
    bundle
    ```

1. Reload your shell.

    ```shell
    source ~/.bash_profile
    ```

1. Log into Heroku with the Heroku Toolbelt and add your public key

    ```shell
    heroku login
    heroku keys:add
    ```

1. Add Heroku repositories remotes (so you can deploy).

    ```shell
    heroku git:remote -a jellyposter
    ```

1. Prepare the test database.

    ```shell
    bundle exec rake db:test:prepare
    ```

1. Install yarn.

    ```shell
    brew install yarn
    ```

1. Install packages.

    ```shell
    yarn
    ```

1. Get the [environment variables](https://github.com/experiment/experiment-prod/wiki/Environment-Variables).

1. Boot up the server and be happy!

## Starting the services

To start the rails server

```shell
bundle exec rails s
```

To start webpacker

```shell
bin/webpack-dev-server
```

To start sidekiq

```shell
bundle exec sidekiq
```


## Docker

If you prefer to use Docker, you can set things up the first time using:
```
$ docker-compose build
$ docker-compose run app .docker/startup.sh
```

You can run the server and other services using the following command:

```
$ docker-compose up
```

This will start the rails server, sidekiq, webpacker, redis, postgres, grobid, and figures. If you just want to run the external services in docker, you can do so using:

```
$ docker-compose up grobid figures
```

To run an interactive rails console on the container:

```sh
docker exec -it $( docker ps | grep jelly | awk "{print \$1}" | head -n 1 ) bin/rails c
```