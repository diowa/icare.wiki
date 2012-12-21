Welcome to the icare wiki!

* [[To Do]]
* [[Setup Facebook App]]
* [[Deploy on Heroku]]

Upgrading scripts
=================

## From 0.6.3 to 0.6.4+
```ruby
User.all.each { |u| u.references.each { |r| r.set(:read_at, r.read); r.unset :read } }
Conversation.all.each { |c| c.messages.each { |m| m.set(:read_at, m.read); m.unset :read } }
```

## From 0.5.2 to 0.5.3+

**Please delete all references**

```ruby
User.all.each{ |u| u.unset :references }
```
