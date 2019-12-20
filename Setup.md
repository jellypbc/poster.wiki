To get started with this app, make sure you have Ruby (check out [https://github.com/rbenv/rbenv](rbenv)) and [https://nodejs.org/en/download/](Node)/[https://yarnpkg.com/lang/en/docs/install/#mac-stable](Yarn) set up.

```
rbenv install 2.5.7; rbenv local 2.5.7
gem install bundler
bundle install
yarn
rake db:create db:setup db:seed
```

This will also create a sample post to just for showing the post editor.

To start the server, run:

```
rails server
```

And also run the webpack-dev-server:

```
bin/webpack-dev-server
```



### Docker Provisioning

If you prefer to use Docker Compose, you can quickly set things up using:
```
$ docker-compose build
$ docker-compose run backend yarn install
$ docker-compose run backend ./.docker/setup.sh
```

You can run the Rails up using the following command:

```
$ docker-compose up rails
```

If you want to run Webpack Dev server as well:

```
$ docker-compose up rails webpacker
```