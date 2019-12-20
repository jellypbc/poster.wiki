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