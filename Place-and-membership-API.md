Most of the user activities in Cantiga are related to working in context of some project and associated places (groups, and areas). There are some API-s that allow manipulating and fetching the place and membership information.

Understanding the hierarchy model
=================================

There are three types of places: projects, groups and areas. The relationship between them is shown below:

                               Project
                                  |
             +--------------------+----------------+
             |                    |                |
          Group 1              Group 2           Area 5
             |                    |
       +-----+---+          +-----+-----+
       |         |          |           |
     Area 1    Area 2    Area 3       Area 4

Projects are always top-level places. Areas can belong directly to the project, or be assigned to groups. Groups form the intermediate level and currently cannot be nested.

Project place represents a single project within the non-profit organization. Projects are isolated and the visibility of most data is restricted to the current project only. Especially, it is not possible for the users to view profiles of the members of other projects. Many application settings and the list of enabled modules are also configured at the project level: e.g. it is possible to enable the discussion module in Project A, and disable it in Project B. This feature allows using the same instance of Cantiga for managing multiple distinct projects. All of the associated places (groups and areas) use the configuration of their parent project.

Groups form the intermediate level of place hierarchy. They are created by the project managers, and they can represent any kind of organizational division within the organization. Currently, the groups cannot be nested, but this feature is planned for the future releases.

Large projects in the non-profit organization can span over multiple cities, provinces or countries. *Area place* represents a unit that is responsible for organizing the project in a certain geographical area (hence the name). Areas can be managed directly by the project, or assigned to groups.

Areas can be a part of the non-profit organization. In this model, they are created by project managers, similarly to groups.

Areas can also be run by independent volunteers under the supervision of the non-profit organization. In this model, Cantiga supports registration of new areas by individuals, and the process for verifying and approving the area creation requests.

It is also possible to disable support for areas in the project.

Place membership
----------------

To understand how membership management works in Cantiga, let's take a look of how places actually work. Each place has its own workspace: with a separate menu, and different set of functionalities. Workspaces usually allow viewing the same data from different perspectives. As an example, let's take a look at the area management controller:

* in the project workspace, it allows managing all the areas within the project,
* in the group workspace, it allows managing only the areas assigned to the current group,
* in the area workspace, the controller has no sense, so it is not available.

To work on an area, the user must enter the workspace for a particular area, e.g. by selecting it from the drop-down list available on the top bar. The user is a member of the given place, if he/she can access its workspace. It is possible to be a member of multiple places within the same project, including being a project member, and area leader at the same time.

Place and membership model
==========================

The basic information about place hierarchy can be found in `cantiga_places` table. There are also separate tables for particular place types:

 * `cantiga_projects` - projects,
 * `cantiga_groups` - groups,
 * `cantiga_areas` - areas.

The data model related to places and membership can be found in `Cantiga\Components\Hierarchical` namespace.

Accessing membership information
--------------------------------

There are two ways of accessing the membership information of the current user for the currently selected place:

First way: through argument resolvers

    public function someAction(Membership $membership)
    {
       // action code
    }

Second way: through `MembershipStorageInterface` and `cantiga.user.membership.storage` service:

    public function __construct(MembershipStorageInterface $membershipStorage)
    {
        if ($membershipStorage->hasMembership()) {
            $membership = $membershipStorage->getMembership();
        }
    }

Using the `Membership` instance, you can access the entity of the current place, the membership details (including the role), and the list of other places the user is member of.

All the controllers that work in the context of some place, provide also `$this->getActiveProject()` method as a shortcut to the current project entity.

Workspace controllers
---------------------

Each type of workspace has a different base controller:

 * `ProjectPageController` - controller available only in the project workspace,
 * `GroupPageController` - controller available only in the group workspace,
 * `AreaPageController` - controller available only in the area workspace,
 * `WorkspaceController` - controller available for projects, areas and groups.

Initially, Cantiga did not offer the last type of controller. Hence, in some parts of the code you can still find the same controller implemented two or three times, separately for each place type. Such controllers are now being progressively rewritten to `WorkspaceController` which should be used for most of the new development. Place-specific controllers shall be used only if the given functionality is restricted only to the certain type of place.

Routing
-------

In the URL-s, the place is identified by a unique slug (a sequence of 12 random alphanumeric characters). All the place-specific routes shall follow the pattern:

    /s/{slug}/[custom part]

The controllers offer `$this->getSlug()` method that returns the slug of the current place for faster access. In Twig templates, it is possible to use a special function `spath()` that automatically adds the current slug to the list of the route parameters.

Note: some of the older controllers still use place-specific routes: `/project/{slug}/...`, `/group/{slug}/...`. These routes are progressively replaced with the new convention and shall not be used in the new development.

Checking permissions
--------------------

Checking the permissions within the current place is done with `isGranted()` method provided by Symfony. Different types of rights are recognized:

 * `MEMBEROF_PROJECT`, `MEMBEROF_GROUP`, `MEMBEROF_AREA`, `MEMBEROF_ANY` - controllers that work with multiple place types, can use these rights to activate certain option only when viewed from the perspective of the given place types,
 * `PLACE_MANAGER`, `PLACE_MEMBER`, `PLACE_VISITOR` - checks the membership roles,
 * `RIGHT_VIEW_CONTACT_DATA` - checks whether the user can view the contact data of the members of downstream places.