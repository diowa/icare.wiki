Welcome to the icare wiki!

* [[To Do]]
* [[Setup Facebook App]]
* [[Deploy on Heroku]]

Upgrading scripts
=================

## From 0.5.2 to 0.5.3+

**Please delete all references**

```
User.all.each{ |u| u.unset :references }
```

