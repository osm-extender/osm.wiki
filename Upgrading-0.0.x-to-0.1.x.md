# Background

The Api class is becoming a god object, rather than let this continue (with the resulting increase in technical debt) a refactoring exercise is under way. The Api class is now becoming a class which has information necessary to communicate with OSM's API (and very little else). Other classes which traditionally just held data will now do more (jobs which were done by Api), to aid with this they will inherit from a Model class. You find our more about this (including progress) by seeing [Issue 31](https://github.com/robertgauld/osm/issues/31).


# What you need to do

Rather than calling methods on an instance of Api, you'll be calling them on an instance of a different class passing them an instance of Api. The following list should show the changes you need to make (the list will be updated as the code changes).

## Configuration

```ruby
# Was
#  Osm::Api.configure(
#    :api_id     => 'YOU WILL BE GIVEN THIS BY ED AT OSM',
#    :api_token  => 'YOU WILL BE GIVEN THIS BY ED AT OSM',
#    :api_name   => 'YOU WILL GIVE THIS TO ED AT OSM',
#    :api_site   => :scout,      # or :guide
#    :cache      => Rails.cache, # Optional
#    :debug      => true,        # Optional
#  )

# Now
  Osm::configure(
    :api => {
      :default_site => :osm, # or :ogm
      :osm => {              # or :ogm (both an :osm and :ogm config are allowed
        :id    => 'YOU WILL BE GIVEN THIS BY ED AT OSM',
        :token => 'YOU WILL BE GIVEN THIS BY ED AT OSM',
        :name  => 'YOU WILL GIVE THIS TO ED AT OSM',
      },
      :debug => true, # Optional
    },
    :cache => {
      :cache          => Rails.cache, # Optional
      :ttl            => 1800,        # Optional
      :prepend_to_key => 'OSMAPI',    # Optional
    },
  )
```


## Authorizing a user

```ruby
# Was
# Osm::Api.new.authorize('user email address', 'user password')
# Returning {'userid' => 'ID for the user', 'secret' => 'Secret for the user'}

# Now
Osm::Api.authorize('user email address', 'user password')
# Returning {:user_id => 'ID for the user', :secret => 'Secret for the user'}
```


## Checking permissions
```ruby
# Was
# api = Osm::Api.new('user_id', 'user_secret')
# api.get_section(section_id).role.can_<read|write>?(key)

# Now
api = Osm::Api.new('user_id', 'user_secret')
Osm::Model.get_user_permissions(api)             # For all sections -> {section_id => permissions_hash}
Osm::Model.get_user_permissions(api, section_id) # For a section    -> {:permission => array_of_what_can_do}
```


## Sections

```ruby
# Was
# api = Osm::Api.new('user_id', 'user_secret')
# api.get_roles                # Get all roles (which includes all sections)
# api.get_section(section_id)  # Get a section

# Now
api = Osm::Api.new('user_id', 'user_secret')
Osm::Section.get_all(api)         # Get all sections
Osm::Section.get(api, section_id) # Get a section
```


## Terms

```ruby
# Was
# api = Osm::Api.new('user_id', 'user_secret')
# api.get_terms                              # Get all terms for all sections
# api.get_term(term_id)                      # Get a term
# api.create_term(attributes)                # Create a new term in OSM
# api.update_term(term)                      # Update an existing term in OSM
# Osm::find_current_term_id(api, section_id) # Get the ID of the current term

# Now
api = Osm::Api.new('user_id', 'user_secret')
Osm::Term.get_all(api)                       # Get all sections
Osm::Term.get(api, term_id)                  # Get a term
Osm::Term.get_for_section(api, section_id)   # Get terms for a section
Osm::Term.create(api, attributes)            # Create a new term in OSM
Osm::Term.get_current_term(api, section_id)  # Get the current term for a section
term.update(api)                             # Update an existing term in OSM
```


## Members

```ruby
# Was
# api = Osm::Api.new('user_id', 'user_secret')
# api.get_members(section)   # Get all members for a section

# Now
api = Osm::Api.new('user_id', 'user_secret')
Osm::Member.get_for_section(api, section)   # Get all members for a section
```


## API Access

```ruby
# Was
# api = Osm::Api.new('user_id', 'user_secret')
# api.get_api_access(section)          # Get all Api Access permissions for a section and API user
# api.get_our_api_access(section)      # Get Api Access permissions for our API on a section

# Now
api = Osm::Api.new('user_id', 'user_secret')
Osm::ApiAccess.get_all(api, section)      # Get all Api Access permissions for a section and API user
Osm::ApiAccess.get(api, section, for_api) # Get Api Access permissions for a section, API user and a given API
Osm::ApiAccess.get_ours(api, section)     # Get Api Access permissions for our API on a section
```


## Activity

```ruby
# Was
# api = Osm::Api.new('user_id', 'user_secret')
# api.get_activity(activity_id)

# Now
api = Osm::Api.new('user_id', 'user_secret')
Osm::Activity.get(api, activity_id)
```


## Badges

```ruby
# Was
# api = Osm::Api.new('user_id', 'user_secret')
# api.get_due_badges(section)          # Get due badges
# api.get_badge_stock_levels(section)  # Get stock

# Now
api = Osm::Api.new('user_id', 'user_secret')
Osm::DueBadges.get(api, section, term) # Get due badges
section.get_badge_stock(api)           # Get stock
```


## Groupings

```ruby
# Was
# api = Osm::Api.new('user_id', 'user_secret')
# api.get_groupings(section)

# Now
api = Osm::Api.new('user_id', 'user_secret')
Osm::Grouping.get_for_section(api, section)
```


## Evenings

```ruby
# Was
# api = Osm::Api.new('user_id', 'user_secret')
# api.get_programme(section, term)                         # Get the programme for a section and term
# api.create_evening(section, meeting_date)                # Create a new evening in OSM/OGM
# api.get_badge_requirements_for_evening(section, evening) # Get the list of badge requirements met on an evening
# api.uodate_evening(evening)                              # Update an evening in OSM/OGM

# Now
api = Osm::Api.new('user_id', 'user_secret')
Osm::Evening.get_programme(api, section)        # Get the programme for a section and term
Osm::Evening.create(api, section, meeting_date) # Create a new evening in OSM/OGM
evening.get_badge_requirements(api)             # Get the list of badge requirements met on an evening
evening.update(api)                             # Update an evening in OSM/OGM
```


## Section Notepads

```ruby
# Was
# api = Osm::Api.new('user_id', 'user_secret')
# api.get_notepads()  OR  api.get_notepad(section)

# Now
api = Osm::Api.new('user_id', 'user_secret')
section.notepad(api)
```


## Events

```ruby
# Was
# api = Osm::Api.new('user_id', 'user_secret')
# api.get_events(section)                          # Get all events for a section
# api.get_event(section, event_id)                 # Get a single event
# api.get_event_fields(event)                      # Get the fields for an event
# api.get_event_attendance(event)                  # Get the attendance for an event
# api.create_event(event)                          # Create an event in OSM
# api.update_event(event)                          # Update an event in OSM
# api.delete_event(event)                          # Delete an event from OSM
# api.add_event_field(eveny, field_label)          # Add a field to an event
# api.update_event_attendance(event, event_attendance, field_id)  # Update a member's attendance at an event

# Now
api = Osm::Api.new('user_id', 'user_secret')
Osm::Event.get_for_section(api, section)    # Get all events for a section
Osm::Event.get(api, section, event_id)      # Get a single event
Osm::Event.create(api, parameters)          # Create an event in OSM
event.update(api)                           # Update an event in OSM
event.delete(api)                           # Delete an event from OSM
event.get_attendance(api)                   # Get attendance for an event
event.add_field(api, label)                 # Add a field to an event
event_attendance.update(api, field_id)      # Update a member's attendance at an event
```


## Register

```ruby
# Was
# api = Osm::Api.new('user_id', 'user_secret')
# api.get_register_structure(section)  # Get the structure for a register (field names)
# api.get_register_data(section)       # Get the data for a register (field data)
# api.update_register(data)            # Update attendance for a date

# Now
api = Osm::Api.new('user_id', 'user_secret')
Osm::Register.get_structure(api, section)   # Get the structure for a register (field names)
Osm::Register.get_attendance(api, section)  # Get the data for a register (field data)
Osm::Register.update_attendance(data)       # Update attendance for a date
```


## Flexi Records

```ruby
# Was
# api = Osm::Api.new('user_id', 'user_secret')
# api.get_flexi_record_fields(section, id) # Get structure
# api.get_flexi_record_data(section, id)   # Get data

# Now
api = Osm::Api.new('user_id', 'user_secret')
Osm::FlexiRecord.get_fields(api, section, id)  # Get structure
Osm::FlexiRecord.get_data(api, section, id)    # Get data
```
