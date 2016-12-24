This is the summary of changes necessary to execute in order to release Cantiga 1.0.

Must-have features:

* [DONE] discussion module:
  - discussion channels,
  - posting messages,
  - separate discussions for area/group.

Smaller features and improvements:

* importing areas from previous project,
* [DONE] new user contact data management,
* working with archived projects.

Code improvements:
* [DONE] migration to PHP7/Symfony 3
* [DONE] integration with Travis CI,
* [DONE] clean-up of various hacks related to controllers,
* if possible, remove the workaround for changing the controller method visibility from *public* to *protected* in Symfony 3.0,
* [DONE] update or remove the code generators.

Moved for future releases
=========================

* new build system for JS/CSS,
* event calendar,
* task management,
* tracking user activity,
* participant module (registration forms, etc.)
* CMS for building a public website that uses the data from the system,
* mass mailing solution.