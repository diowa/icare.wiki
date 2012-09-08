# Deploy on Heroku

A fast guide on how to deploy icare on [heroku](http://www.heroku.com) 

## Prerequisites

1. git: http://git-scm.com/
2. Heroku Toolbelt: https://toolbelt.heroku.com/

## Instructions

Replace ```appname``` with a name of your choice
 
1. Setup a new application
```
heroku create appname --stack cedar --remote production
```

2. Enable branch tracking
```
git config push.default tracking
```

3. Set app to track master branch
```
git branch --set-upstream master production/master
```

4. Add add-ons
```
heroku addons:add mongolab:starter
heroku addons:add redistogo:nano
```

5. Add plugins
```
heroku labs:enable user_env_compile
```

6. Setup environment variables
```
heroku config:add APP_BASE_URL=http://appname.herokuapp.com/
heroku config:add SECRET_TOKEN=xxx
heroku config:add FACEBOOK_NAMESPACE=xxx
heroku config:add FACEBOOK_APP_ID=xxx
heroku config:add FACEBOOK_SECRET=xxx
```

7. Setup Google Analytics (if needed)
```
heroku config:add GOOGLE_ANALYTICS_IDL=UA-XXXXXXXX-X
```

8. Push!
```
git checkout master
git push
```

9. Create db indexes and populate db with some default objects
```
heroku run rake db:mongoid:create_indexes db:seed
```


## Notes
On free Heroku hosting, the "Share on Facebook Timeline" feature will not work. You need at least one background process (*worker dyno*). Check [Heroku Pricing](http://www.heroku.com/pricing/) for more information about worker dynos.


## Facebook Open Graph configuration
Check our wiki page: [[Setup Facebook Open Graph]]
