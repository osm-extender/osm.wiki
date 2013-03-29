# Background

## DueBadges has changed to allow easier mapping of the details to the rest of a scout.

  * The by\_member attribute now uses scout\_id as the key
  * Addition of member\_names attribute to allow fetching of members names (the old key for the by\_member attribute)
  * descriptions attribute has been renamed to badge\_names for consistency

## Register has changed to use symbols not strings for attendance.

This improves consistency through the gem and is being done now since the other changes in the bump to 0.5.x will break your code anyway. The used symbols are:
  * :yes (was "Yes")
  * :advised\_absence (was "No")
  * :unadvised\_absence (was nil)

## If you don't use DueBadges or Register

Then you can safely stop reading here as your code should not have been broken by these changes.


# What you need to do

## Displaying the total number of badges due to each member
```ruby
# Was
due_badges = Osm::Badges.get_due_badges(api, section)
due_badges.by_member.each do |name, badges|
  puts "#{name} is due #{badges.size} badge(s)."
end

# Now
due_badges = Osm::Badges.get_due_badges(api, section)
names = due_badges.member_names
due_badges.by_member.each do |member_id, badges|
  puts "#{names[member_id]} is due #{badges.size} badge(s)."
end
```

## Getting attendance
```ruby
# Was
# Now
```