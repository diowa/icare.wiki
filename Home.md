Welcome to the icare wiki!

* [[To Do]]
* [[Setup Facebook App]]
* [[Deploy on Heroku]]

Upgrading scripts
=================

## From 0.5.2 to 0.5.3+
```ruby
User.all.each do |u|
  u.references.all.each do |r|
    r.set :incoming, r[:references_incoming] if r[:references_incoming]
    r.set :outgoing, r[:references_outgoing] if r[:references_outgoing]
    r.unset :references_incoming
    r.unset :references_outgoing
  end
end
```