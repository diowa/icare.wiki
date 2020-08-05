Ruby on Rails
=============

**NOTE**: This wiki is about setting up a new development environment. If you have suggestions or just find mistakes/typos feel free to edit this wiki.

This guide has been tested on Ubuntu 20.04 (Focal Fossa).

### RVM
```
gpg --keyserver hkp://pool.sks-keyservers.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
sudo apt-get install software-properties-common
sudo apt-add-repository -y ppa:rael-gc/rvm
sudo apt-get update
sudo apt-get install rvm
echo 'source "/etc/profile.d/rvm.sh"' >> ~/.bashrc
```

Reboot the system

Ref:
- https://rvm.io/rvm/install
- https://github.com/rvm/ubuntu_rvm

Install requirements with `rvm requirements`

Usually `rvm requirements` will install:
```
sudo apt-get install build-essential openssl libreadline6 libreadline6-dev curl git-core zlib1g zlib1g-dev libssl-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt-dev autoconf libc6-dev ncurses-dev automake libtool bison subversion pkg-config
```
Note: You need to have ```nodejs``` installed on your system.

### Ruby
```
rvm install 2.3.0 --verify-downloads 1
rvm use 2.3.0 --default
```


### RubyGems
```
rvm rubygems current

```


### Rails and Bundler
```
gem install rails
gem install bundler
```

To complete correctly the installation of ```rails```, be sure that you have ```libgmp-dev``` installed.


Database
========

### MongoDB
```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10
sudo sh -c "echo deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen >> /etc/apt/sources.list.d/10gen.list"
sudo apt-get update
sudo apt-get install mongodb-10gen
```

By default mongodb will accept every connection.

If you are developing on a public server, be sure to accept connections only from localhost
by adding ```bind_ip = 127.0.0.1``` to ```/etc/mongodb.conf```


Background processing
=====================

### Redis
```
sudo sh -c "echo \"deb http://packages.dotdeb.org squeeze all\ndeb-src http://packages.dotdeb.org squeeze all\" >> /etc/apt/sources.list.d/dotdeb.org.list"
wget -q -O - http://www.dotdeb.org/dotdeb.gpg | sudo apt-key add -
sudo apt-get update
sudo apt-get install redis-server
```


Git and Github
==============

```
sudo apt-get install git
git config --global user.name "Your Name Here"
git config --global user.email "your_email@youremail.com"
git config --global credential.helper cache
git config --global core.editor vi
```
Then [Set up your SSH Keys](https://help.github.com/articles/generating-ssh-keys)


Local development
=================

### Clone the repository
```
git clone git@github.com:diowa/icare.git
cd icare
git checkout -b develop origin/develop
git pull
```

### Install gems
Switch to ```icare``` folder and run
```
rvm use 2.3.0@icare --create
rvm use 2.3.0@icare
bundle install
```

### Configuration
```
cp config/settings/local.rb.example config/settings/local.rb
gedit config/settings/local.rb &
```

Replace ```gedit``` with your editor

1. Generate a new secret_token with ```rake secret``` and replace ```SECRET_TOKEN```
2. [Configure a new facebook app for local development](https://github.com/diowa/icare/wiki/Setup-Facebook-App) and replace ```NAMESPACE```, ```FACEBOOK_APP_ID``` and ```FACEBOOK_SECRET```.


### Create Indexes
```
RAILS_ENV=test rake db:mongoid:create_indexes
rake db:mongoid:create_indexes
```

Run icare
=========
At this point, you should be able to properly run icare, but before:

1. Ensure your mongodb server is up and running
2. Start Redis server: ```redis-server```
3. Start a worker process: ```bundle exec rake resque:work QUEUE=*```

Now you can run the application with the default ```rails s``` command

Optional Steps
==============

### Heroku Toolbelt
```
wget -qO- https://toolbelt.heroku.com/install-ubuntu.sh | sh
heroku login
```

1. Login with your credentials
2. Follow [Instructions for an existing application](https://github.com/diowa/icare/wiki/Deploy-on-Heroku)


### gitflow
```
apt-get install git-flow
```

Run ```git flow init``` with default settings in the repository folder


# RailsPanel
```
https://chrome.google.com/webstore/detail/railspanel/gjpfobpafnhjhbajcjgccbbdofdckggg
```

- - -

### References
* https://www.digitalocean.com/community/articles/how-to-install-ruby-on-rails-on-ubuntu-12-04-lts-precise-pangolin-with-rvm
* http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/
* http://vvv.tobiassjosten.net/linux/installing-redis-on-ubuntu-with-apt/
* https://help.github.com/articles/set-up-git
* https://help.github.com/articles/generating-ssh-keys
* https://toolbelt.heroku.com/debian
* https://github.com/nvie/gitflow/wiki/Linux