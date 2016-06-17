This is the summary of changes necessary to execute in order to release Cantiga 1.0.

Must-have features:

* discussion board:
  - boards at various levels: specific to a single workspace, multi-workspace,
  - topics and posts,
  - basic permission system,
  - text formatting,
  - making announcements, pinning topics,
  - moderation capabilities.
* event calendar:
  - different types of events,
  - restricting different types of events to certain type of workspace (project/group/area),
  - event visibility management,
  - participation management for project/group/area members,
* basic task manager:
  - simple state transitions, comments, labels,
  - ability to create private and public tasks.

Nice-to-have features:

* participant management:
  - public registration form, list of participants, export, registration settings, customization.
* CMS for building a public website that uses the data from the system,
* mass mailing solution.

Smaller features and improvements:

* importing areas from previous project,
* new user privacy management,
* working with archived projects,
* tracking user activity,
* additional admin tools.

Code improvements:
* [DONE] migration to PHP7/Symfony 3
* new build system for JS/CSS,
* integration with Travis CI,
* clean-up of various hacks related to controllers,
* if possible, remove the workaround for changing the controller method visibility from *public* to *protected* in Symfony 3.0,
* update or remove the code generators.