# Introduction

In order to help keep the cache organised (or at least to know where to look to
see if something's already bee retrieved) it is nessecary to define what keys
should be used. This gem uses a defined hierachy to achieve this.


# The Hierachy

A key will generally look like this: [prepend]-[version]-[osm|ogm]-[key]

  * Where [prepend] is the user changeable text prepended to each key ('OSMAPI' by default)
  * And [version] is the gem version (for versios >= 1.2.18)
  * And [osm|ogm] is the site used (Online Scout Manager or Online Guide Manager)
  * And [key] is the key created for the object. This also follows a pattern: [class.name.downcase]-[key]

Examples:

  * 'sections-[osm\_user\_id]' - An Array of the IDs of Section's which the user can access
  * 'section-[section\_id]' - An individual section
  * 'permissions-[osm\_user\_id]' - A Hash of permissions the user has on each section (keys are section IDs)
  * 'terms-[osm\_user\_id]' - An Array of the IDs for Terms the user can access
  * 'term-[term\_id]' - An individual term
  * 'members-[section\_id]-[term\_id]' - Members of a section in a term
  * 'member\_photo-[section\_id]-[black\_and\_white]' - Photo of a member
  * 'api\_access-[user\_id]-[section\_id]' - An Array of API IDs for access a user has granted for a section
  * 'api\_access-[user\_id]-[section\_id]-[api\_id]' - The api access permissions a user has granted for a section to a specific API
  * 'activity-[activity\_id]-[version]' - An activity
  * 'due\_badges-[section\_id]-[term\_id]' - Due badges for a given section and term
  * 'groupings-[section\_id]' - The groupings for a section
  * 'programme-[section\_id]-[term\_id]' - The programme for a section/term
  * 'badge\_requirements-[section\_id]-[evening\_id]' - The badge requirements met on an evening
  * 'notepad-[section\_id]' - The notepad for a give section
  * 'events\_list-[section\_id]' - An Array of Hashes of basic event details for a section
  * 'events-[section\_id]' - An Array of IDs of Events which belong to a section
  * 'event-[event\_id]' - An individual event
  * 'event\_attendance-[event\_id]-[term\_id]' - Attendance for an event
  * 'event\_attendance\_audit-[event\_id]-[member\_id]' - Audit trail for a member's attendance at an event
  * 'register\_structure-[section\_id]-[term\_id]' - The structure for a term's register
  * 'register\_attendance-[section\_id]-[term\_id]' - The data for a term's record
  * 'flexi\_record\_columns-[flexi\_record\_id]' - The structure for a flexi record
  * 'flexi\_record\_data-[flexi\_record\_id]-[term\_id]' - The data for a flexi record
  * 'badge\_stock-[section\_id]' - The badge stock for a section
  * 'badges-[section\_type]-[badge\_type]' - The list of badge details for a given section type and badge type
  * 'badge\_data-[section\_id]-[term\_id]-[badge\_id]-[badge\_version]' - The list of met badge requirements for a section, term and badge
  * 'badge\_summary-[section\_id]-[term\_id]-[badge\_type]' - The sumarry of earnt badges for a section, term and badge type
  * 'badge\_module\_completion\_data' - The extra completion data for badge modules (since we need to use 2 queries to get everything)
  * 'sms\_delivery\_reports-[section\_id]' - The SMS delivery reports for a section
  * 'gift\_aid\_donations-[section\_id]-[term\_id]' - The donations made
  * 'gift\_aid\_data-[section\_id]-[term\_id]' - The data for donations
  * 'budgets-[section\_id]' - The budgets for a section
  * 'invoice-[invoice\_id]' - An invoice
  * 'invoice\_ids-[section\_id]' - The invoice IDs for a section
  * 'invoice\_items-[invoice\_id]' - Items for an invoice
  * 'sms\_credits-[section\_id]' - The remaining SMS credits for a section
  * 'user\_roles-[osm\_user\_id]' - The roles for the user
  * 'email\_delivery\_reports-[section\_id]' - The email delivery reports for a section
  * 'email\_delivery\_reports\_email-[section\_id]-[delivery\_report\_id] - The general email which was sent
  * 'email\_delivery\_reports\_email-[section\_id]-[delivery\_report\_id]-[recipient\_id] - The email which was sent
  * 'myscout-parent\_login\_history-[section\_id]' - Login history for My.SCOUT
  * 'myscout-template-[section\_id]-[template\_id]' - My.SCOUT template
  * 'online\_payments-schedule\_list-[section\_id]' - A simple list of schedule ID and name for a section
  * 'online\_payments-schedule-[schedule\_id]' - A payment schedule
  * 'online\_payments-for\_members-[schedule\_id]-[term\_id]' - Payment records for a payment schedule
