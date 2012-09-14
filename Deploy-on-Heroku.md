# Deploy on Heroku

A fast guide on how to deploy icare on [heroku](http://www.heroku.com) 

## Prerequisites

1. git: http://git-scm.com/
2. Heroku Toolbelt: https://toolbelt.heroku.com/

## Instructions

Replace ```appname``` with a name of your choice
 
1. Setup a new application
```
heroku create appname --remote production
```

2. Enable branch tracking
```
git config push.default tracking
```

3. Add add-ons
```
heroku addons:add mongolab:starter
heroku addons:add redistogo:nano
```

4. Add plugins
```
heroku labs:enable user_env_compile
```

5. Setup environment variables
```
heroku config:add APP_BASE_URL=http://appname.herokuapp.com/
heroku config:add SECRET_TOKEN=xxx
heroku config:add FACEBOOK_NAMESPACE=xxx
heroku config:add FACEBOOK_APP_ID=xxx
heroku config:add FACEBOOK_SECRET=xxx
```

6. Setup Google Analytics (if needed)
```
heroku config:add GOOGLE_ANALYTICS_ID=UA-XXXXXXXX-X
```

7. Push!
```
git checkout master
git push production master
```

8. Create db indexes and populate db with some default objects
```
heroku run rake db:mongoid:create_indexes db:seed
```

9. Set up to track remote branch production/master from master. In this way you can simply launch ```git push``` from master branch instead of ```git push production master``` to deploy on heroku
```
git branch --set-upstream master production/master
```


## Notes
On free Heroku hosting, the "Share on Facebook Timeline" feature will not work. You need at least one background process (*worker dyno*). Check [Heroku Pricing](http://www.heroku.com/pricing/) for more information about worker dynos.


## References
https://devcenter.heroku.com/articles/multiple-environments