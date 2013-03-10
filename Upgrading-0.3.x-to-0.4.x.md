# Background

Event has changed, mainly to allow interogatting the attendance value beyound just true and false, whilst this was being done a number of other enhance which would also break the way you use the gem were made.


# What you need to do


## Getting First name, Last name, DoB and Attending
```ruby
# Was
event_attendances = event.get_attendance(api)
event_attendance = event_attendances[0]
event_attendance.fields['firstname']
event_attendance.fields['lastname']
event_attendance.fields['dob']
event_attendance.fields['attending']

# Now
event_attendances = event.get_attendance(api)
event_attendance = event_attendances[0]
event_attendance.first_name
event_attendance.last_name
event_attendance.date_of_birth
event_attendance.attending
```


## Getting a field's value
Use the same attribute (fileds) howeber the key has changed from a String (e.g. "f_1", "f_2") to a Fixnum (e.g. 1, 2).


## Updating an Event::Attendance
```ruby
# Was
event_attendances = event.get_attendance(api)
event_attendance = event_attendances[0]
# Change event_attendance
event_attendance.update(api, field_id)

# Now
event_attendances = event.get_attendance(api)
event_attendance = event_attendances[0]
# Change event_attendance
event_attendance.update(api)
```
