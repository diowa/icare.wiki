# Deploy on Heroku

A fast guide on how to deploy icare on [heroku](http://www.heroku.com), with [heroku-toolbelt](https://toolbelt.heroku.com/)

Replace ```appname``` with a name of your choice
 
* Setup a new application
```
heroku create appname --stack cedar --remote production
```

* Enable branch tracking
```
git config push.default tracking
```

* Set app to track master branch
```
git branch --set-upstream master production/master
```

* Add add-ons
```
heroku addons:add mongolab:starter
heroku addons:add redistogo:nano
```

* Add plugins
```
heroku labs:enable user_env_compile
```

* Setup environment variables
```
heroku config:add APP_BASE_URL=http://appname.herokuapp.com/
heroku config:add SECRET_TOKEN=xxx
heroku config:add FACEBOOK_APP_ID=xxx
heroku config:add FACEBOOK_SECRET=xxx
```

* Push!
```git checkout master
git push
```

* Create db indexes and populate db with some default objects
```
heroku run rake db:mongoid:create_indexes db:seed
```