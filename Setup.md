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
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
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

1. Install ruby 3.0.0

    ```shell
    ruby-build 3.0.0 ~/.rubies/ruby-3.0.0
    ```

1. Install rbenv

   ```shell 
   brew install rbenv
   rbenv install 3.0.0
   ```

1. Set ruby version to 3.0.0

    ```shell
    rbenv global 3.0.0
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
    brew tap heroku/brew && brew install heroku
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
## Linux Setup

This setup was tested on Ubuntu 16.04. If something doesn't work for you, or you'd just like to know more about a particular step, feel free to ask a developer (via slack).

1. Install [Homebrew](http://mxcl.github.com/homebrew/). If there are issues, you can find more detailed installation instructions [here.](https://docs.brew.sh/Installation)

   ```shell
   mkdir homebrew && curl -L https://github.com/Homebrew/brew/tarball/master | tar xz --strip 1 -C homebrew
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

1. Install ruby 3.0.0

   ```shell
   ruby-build 3.0.0 ~/.rubies/ruby-3.0.0
   ```

1. Install rbenv

   ```shell 
   brew install rbenv
   rbenv install 3.0.0
   ```

1. Set ruby version to 3.0.0

   ```shell
   rbenv global 3.0.0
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

1. Install node. 

   ```shell
   brew install node
   ```

##### Postgres Setup

More detailed instructions for what is happening during these steps can be found [here.](https://www.digitalocean.com/community/tutorials/how-to-use-postgresql-with-your-ruby-on-rails-application-on-ubuntu-18-04)

1. Install [Postgres](http://www.postgresql.org/). 

   ```shell
   sudo apt update
   sudo apt install postgresql postgresql-contribbrew install postgresql
   ```

1. Start postgres on boot:

   ```shell
   sudo -i -u postgres
   ```

1. Create a superuser with the same name as your username (referred to as "user") by following the prompts on this command.

   ```shell
   sudo -u postgres createuser -s "user" -P
   ```

1. Store your username password as an environment variable. 

   ```
   echo 'export DB_PASSWORD="YOUR_PASSWORD"' >> ~/.bashrc
   echo 'export DB_USER="USER"' >> ~/.bashsrc
   source ~/.bashrc
   ```

1. Initialize a postgres database.

   ```shell
   yarn install --check-files
   rails db:create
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

##### Redis Setup

More detailed instructions [here.](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-redis-on-ubuntu-18-04)

1. Install [redis.](http://redis.io/)

   ```shell
   sudo apt update
   sudo apt install redis-server
   ```

1. Open /etc/redis/redis.conf and replace  `supervised no` with `supervised systemd`

## Windows Setup
For this setup, please use Windows 10 Build 1909 and above. If something doesn't work for you, or you'd just like to know more about a particular step, feel free to ask a developer (via slack).


1. Install Windows Subsystem for Linux (WSL). You may have to restart your computer after this.
  ```shell
  Enable-WindowsOptionalFeature -Online -FeatureName  Microsoft-Windows-Subsystem-Linux
  ```
2. Install Ubuntu through the Windows App store [here](https://www.microsoft.com/store/productId/9NBLGGH4MSV6). The rest of the installation will be run through the Ubuntu shell. 

3. Ensure Git is installed. 
  ```shell
  git --version
    
  # if git isn't installed
  sudo apt install git
  ```

4. Install dependencies needed for Ruby. 
  
  ```shell
  sudo apt-get update
  sudo apt-get install git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev software-properties-common libffi-dev
  ```
  Additional info can be found [here](https://gorails.com/setup/windows/10).
5. Install rbenv
  ```shell
  git clone https://github.com/rbenv/rbenv.git ~/.rbenv
  echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
  echo 'eval "$(rbenv init -)"' >> ~/.bashrc
  exec $SHELL
  ```
6. Install [ruby-build](https://github.com/sstephenson/ruby-build).

  ```shell
  git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
  echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bashrc
  exec $SHELL
  ```
7. Install Ruby 3.0.0
  ```shell
  rbenv install 3.0.0
  rbenv global 3.0.0
  ruby -v
  ```
8. Install Bundler. Do not use sudo here. If stuck, ask a developer in slack.
  ```shell
  gem install blunder
  rbenv rehash
  ```
9. Install node & yarn.
  ```shell
  curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
  curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
  echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list

  sudo apt update
  sudo apt-get install -y nodejs yarn
  ```  
10. Install rails. 
  ```shell
  gem install rails -v 6.0.2.2
  rbenv rehash
  rails -v
  ```
11. Install heroku toolbelt.
  ```shell
  gem install heroku
  ```
12. Install ImageMagick.
  ```shell
  sudo apt update
  sudo apt install imagemagick
  ```
##### Postgres Setup
1. Install Postgres for Windows [here](https://www.postgresql.org/download/windows/).
2. Connect Postgres with WSL.
  ```shell
  sudo apt update
  sudo apt install libpq-dev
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
##### Redis Setup

1. Install [redis](http://redis.io/).

    ```shell
    sudo apt update
  sudo apt install redis-server
    ```
2. Update the redis config file.
  ```
  sudo nano /etc/redis/redis.conf
  ```

  Find `supervised no` line and change to `supervised systemd` since `Ubuntu` uses the `systemd` init system.

## Jelly Poster Setup

1. [Add your SSH-Keys to Github](https://help.github.com/articles/generating-ssh-keys) if you haven't already.

1. Clone the Jellyposter project.

    ```shell
    git clone git@github.com:jellypbc/poster.git
    ```

1. Go to the jellyposter project directory.

    ```shell
    cd poster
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