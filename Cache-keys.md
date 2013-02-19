# Introduction

In order to help keep the cache organised (or at least to know where to look to
see if something's already bee retrieved) it is nessecary to define what keys
should be used. This gem uses a defined hierachy to achieve this.


# The Hierachy

A key will generally look like this: <prepend>-<osm|ogm>-<key>

  * Where <prepend> is the user changeable text prepended to each key ('OSMAPI' by default)
  * And <osm|ogm> is the site used (Online Scout Manager or Online Guide Manager)
  * And <key> is the key created for the object. This also follows a pattern: <class.name.downcase>-<key>

Examples:

  * Section(s)
    * 'sections-<osm\_user\_id>' - An Array of Osm::Section which the user can access
    * 'section-<section\_id>' - An individual section
    * 'permissions-<osm\_user\_id>' - A Hash of permissions the user has on each section (keys are section IDs)
