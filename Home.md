Welcome to the icare wiki!

* [[To Do]]
* [[Setup Facebook App]]
* [[Deploy on Heroku]]

Upgrading scripts
=================

## From 0.50.2 (and earlier) To 0.50.3+
```ruby
User.where(time_zone: '').update_all time_zone: 'UTC'
```


## From 0.7.14 (and earlier) to 0.7.15+
```ruby
Itinerary.all.each {|i| i.update_attributes(start_address: i[:title].split("-").first.strip, end_address: i[:title].split("-").last.strip); i.unset :title}
```


## From 0.6.3 (and earlier) to 0.6.4+
```ruby
User.all.each { |u| u.update_attribute :username_or_uid, [u.username, u.uid] }
User.all.each { |u| u.rename :facebook_data_updated_at, :facebook_data_cached_at }
User.all.each { |u| u.unset :references }
Conversation.all.each { |c| c.messages.each { |m| m.set(:read_at, m.read); m.unset :read } }
```

run ```rake db:mongoid:create_indexes``` too

## From 0.5.2 (and earlier) to 0.5.3+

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