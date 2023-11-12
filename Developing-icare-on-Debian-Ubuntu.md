Ruby on Rails
=============

**NOTE**: This wiki is about setting up a new development environment. If you have suggestions or just find mistakes/typos feel free to edit this wiki.

This guide has been tested on Ubuntu 22.04 (Jammy Jellyfish).

### Prerequisites
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y gnupg2 libpq-dev software-properties-common git
```

### RVM and NVM
```bash
gpg --keyserver keys.openpgp.org --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
sudo apt-add-repository -y ppa:rael-gc/rvm
sudo apt update && sudo apt install -y rvm
sudo usermod -a -G rvm $USER
echo 'source "/etc/profile.d/rvm.sh"' >> ~/.bashrc
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
```

Reboot the system (really)

Install requirements with `rvm requirements`

Change terminal settings in Ubuntu to load login shell

Ref:
- https://rvm.io/rvm/install
- https://github.com/rvm/ubuntu_rvm
- https://github.com/nvm-sh/nvm

### Node.js

Install Node.js

```bash
nvm install 20
```

### Yarn

Install Yarn

```bash
sudo npm install -g yarn
```

### Ruby
```bash
rvm install 3.2.2 --verify-downloads 1
rvm use 3.2.2 --default
```


### RubyGems
```bash
rvm rubygems current
```


### Rails and Bundler
```
gem install rails bundler
```

To complete correctly the installation of ```rails```, be sure that you have ```libgmp-dev``` installed.


Database
========

### Postgres & Geospatial extensions (PostGIS + GEOS)
```bash
sudo apt install -y postgresql-14 postgresql-14-postgis-3 libgeos-dev
```

Background processing
=====================

### Redis
```
sudo apt install redis-server
```


Git and Github
==============

```
git config --global user.name "Your Name Here"
git config --global user.email "your_email@youremail.com"
git config --global credential.helper cache
git config --global core.editor vi
```
Then [Set up your SSH Keys](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh)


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
bundle install
```
### Install node modules
```
yarn install
```


### Configuration
```bash
cp config/settings/local.rb.example config/settings/local.rb
gedit config/settings/local.rb &
```

Replace `gedit` with your editor

1. Generate a new secret_token with ```rake secret``` and replace ```SECRET_TOKEN```
2. [Configure a new facebook app for local development](https://github.com/diowa/icare/wiki/Setup-Facebook-App) and replace ```NAMESPACE```, ```FACEBOOK_APP_ID``` and ```FACEBOOK_SECRET```.


### Create database
```bash
rake db:create
rake db:migrate
```

Run icare
=========
At this point, you should be able to properly run icare with `rails s` command

Optional Steps
==============

### Heroku Toolbelt (not supported anymore)
```bash
sudo snap install --classic heroku
heroku login
```

1. Login with your credentials
2. Follow [Instructions for an existing application](https://github.com/diowa/icare/wiki/Deploy-on-Heroku)


### gitflow
```bash
sudo apt install git-flow -y
```

Run `git flow init` with default settings in the repository folder


# RailsPanel

https://chrome.google.com/webstore/detail/railspanel/gjpfobpafnhjhbajcjgccbbdofdckggg

- - -

### References
* https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-redis-on-ubuntu-18-04
* https://help.github.com/articles/set-up-git
* https://help.github.com/articles/generating-ssh-keys
* https://toolbelt.heroku.com/debian
* https://github.com/nvie/gitflow/wiki/Linux
