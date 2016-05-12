You need a verified Facebook account<sup>1</sup>

## Configure a new Facebook application
- Login to https://developers.facebook.com/
- Click on **My Apps** -> **Add a New App**
- Select **Website**
- Insert your app's name (eg: `My Icare`) and click on **Create New Facebook App ID**
- Fill in **Contact Email** with a valid email address
- Pick up a Category (maybe *Business* or *Travel*) and click on **Create App ID**
- Click on **Skip Quick Start**
- Click on **Settings** on the left sidebar
- Set a **Namespace** (eg: `myicare`)
- Fill in **App Domains** with your Application domain (eg: `myicare.herokuapp.com`)
- Click on **Add Platform** and select **Website**
- Fill in **Site URL** with your Application url (eg: `http://myicare.herokuapp.com`)
- Save changes, we are done!

## Local Development
We suggest you to create two applications, one for development and another one for staging/production.

For the local application, use `http://lvh.me:3000/` as website entry. Rails 4.2.0+ will not respond to with its default settings, so you should run the server with `rails s -b 127.0.0.1`. Note that **lvh.me** is a free online service that redirects all requests (including subdomains) to localhost

***
<sup>1</sup> Note for Italian developers with H3G mobile phones: use the credit card verification process 'cause you will never receive the activation code via SMS :)