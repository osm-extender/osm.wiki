# Background

Initially you got the list of due badges by using the DueBadge class, whilst this was a quick fix to allow that feature in [OSM Extender]((/robertgauld/OSMExtender)), it does not fit within a sensible hierachy of classes for accessing all the badge related features of [OSM](https://www.onlinescoutmanager.co.uk).
In order to be nice about abreaking code which uses badges I;ve bumped the version number, If you do not use badges you shouldn't need to do anything to upgrade.


# What you need to do


## Getting Due Bades
```ruby
# Was
Osm::DueBadges.get(api, section)

# Now
Osm::Badges.get_due_badges(api, section)
```

## Getting Badge Stock
```ruby
# Was
section = Osm::Section.get(api, id)
section.get_badge_stock(api)

# Now
Osm::badges.get_stock(api, section)
```
