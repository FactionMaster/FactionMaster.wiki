## Introduction
Before going into detail, it is necessary to have a global vision of the functioning. To know the basics of the rooting principle for the menus and the general aspect of the api.
### Rooting
Rooting is currently mainly used for websites and blogs that require quick access to a page from a path: the slug. 
FactionMaster takes up this principle by using a unique slug for each element displayed on the player's screen.
We'll explain the whole API in more detail in the following pages, but the main thing to know is that each time a menu is called, the menu slug is used on the server side to retrieve the corresponding menu from the router. The menu based on a SimpleForm can have a Button Collection which will generate the buttons accessible by the player according to his permissions
### API
The whole API to communicate with the database is done via the MainAPI class, each call to this database is done asynchronously, that's why some Task have been developed to allow to retrieve the result and to do the actions when it has been done, we will detail this further in the wiki.
Most data retrieval is done directly from the server's RAM due to the fact that each data is loaded in variables to allow a fast and safe access to this data.

## Router
When the server is loader, FactionMaster will load all the default routes into the router via the ``init()`` function
From there, all the extensions, when they will have finished to be enabled, will be able to modulate the default routes or to add some to make them accessible.

Each route is registered in the Router on a factory basis, with their slug as index
```php
[
   "aSlug" => RouteClass,
   "anotherSlug" => AnotherRouteClass
]
```
The default slug and routes follow this tree which was set in v3.0.0

**For player with no faction**
```
|_ MainRoute
|   |_ CreateFactionRoute
|   |_ JoinFactionRoute
|   |   |_ JoinSendInvitationRoute
|   |   |_ JoinInvitationSendRoute
|   |   |   |_ ManageJoinInvitationRoute
|   |   |   |   |_ ConfirmationRoute (Delete)
|   |   |_ JoinRequestReceiveRoute
|   |   |   |_ ManageJoinRequestRoute
|   |   |   |   |_ ConfirmationRoute (Accept / Deny)
|   |_ TopFactionRoute
|   |_ ChangeLangueRoute
```

**For player with a faction**
```
|_ MainRoute
|   |_ MembersViewRoute
|   |_ HomesViewRoute
|   |_ MembersOptionRoute
|   |   |_ MembersSendInvitationRoute
|   |   |_ MembersInvitationSendRoute
|   |   |   |_ ManageMemberInvitationRoute
|   |   |   |   |_ ConfirmationRoute (Delete)
|   |   |_ MembersRequestReceiveRoute
|   |   |   |_ ManageMemberRequestRoute
|   |   |   |   |_ ConfirmationRoute (Accept / Deny)
|   |   |_ MembersManageRoute
|   |   |   |_ ManageMemberRoute
|   |   |   |   |_ ManageMemberRankRoute
|   |   |   |   |_ ConfirmationRoute (Kick)
|   |_ FactionOptionRoute
|   |   |_ DescriptionChangeRoute
|   |   |_ MessageChangeRoute
|   |   |_ VisibilityChangeRoute
|   |   |_ ManageLevelRoute
|   |   |   |_ ConfirmationRoute (Level up)
|   |   |_ ManagePermissionRoute
|   |   |   |_ PermissionChangeRoute
|   |   |_ AllianceOptionRoute
|   |   |   |_ ManageAllianceRoute
|   |   |   |   |_ ConfirmationMenu (Break ally)
|   |   |   |_ AllianceSendInvitationRoute
|   |   |   |_ AllianceInvitationSendRoute
|   |   |   |   |_ ManageAllianceInvitationRoute
|   |   |   |   |   |_ ConfirmationRoute (Delete)
|   |   |   |_ AllianceRequestReceiveRoute
|   |   |   |   |_ ManageAllianceRequestRoute
|   |   |   |   |   |_ ConfirmationRoute (Accept / Deny)
|   |_ TopFactionRoute
|   |_ ChangeLangueRoute
|   |_ ConfirmationMenu (Leave / Delete faction)
```

## Collection
When a collection is used, it must also be registered in a factory which will make the link between the object and the slug used.
Collections are indispensable classes when you need to generate buttons that take permissions into account, they manage the display and execution of clicked buttons once the corresponding method is called

Each extension can register new buttons in the basic collections or change buttons already registered in the collections. We will come back to this later.
*Basic collections take the same name as the menu that uses them except that instead of Route, it is Collection as a suffix.*

## Button
Buttons are elements that link with collections, so each will have the necessary permissions to access them. In addition, a dynamic name display is performed by calling the callable each time it is called, but also a storage of the function that will be called when it is clicked.

It can be combined with the image system by adding the image path and type, if the feature is active, the image will be displayed at the same time.

## Reward
Rewards are implemented in FactionMaster but are not very useful except in some cases. Basically they are used for the level system but can be used by expansions to implement new systems.

They will allow you to do actions in :
* **got** -> when the entity calling this reward will receive the reward
* **cost** -> when the entity will pay or be withdrawn the precise reward

## Permission
Permissions are essential to keep all the charm of FactionMaster, indeed they will allow to specify to a button or menu the level of permission required to access it and generate the permission menu according to the rank

For developers, the permissions system accepts Pocketmine permissions in addition to the generic plugin system (see the existing section).

For the display of the permission menu, each player with the current permissions will be able to change the permissions of roles below him. For faction leaders, they will have all the permissions currently available, so the basic one and the one registered by the extension

## Database link
The database link is a complex function because FactionMaster supports multiple servers at the same time, so it is necessary to ensure that they are properly synchronised.
Every x tick defined in the config.yml, the server will launch a synchronisation procedure with the database, whether it is MySQL or SQLITE. This functionality is also available via the /f synchro command.

The synchronization will launch as many asynchronous tasks as there are tables and then keep in memory all the results that have been returned.

The only request which is carried out with each action of the player is the request of top faction because it can be modified by the extension or external plugin.