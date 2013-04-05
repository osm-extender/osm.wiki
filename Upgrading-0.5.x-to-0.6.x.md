# Background

## Badge has changed to make things a bit more sensible.

  * Class method get\_badge\_data\_for\_section(api, section, badge, term=nil, options={}) has become instance method get\_data\_for\_section(api, section, term=nil, options={})


# What you need to do

## Displaying the total number of badges due to each member
```ruby
# Was
datas = Osm::CoreBadge.get_badge_data_for_section(api, section, badge)

# Now
datas = badge.get_data_for_section(api, section)
```

## Getting attendance
```ruby
# Was
# Now
```