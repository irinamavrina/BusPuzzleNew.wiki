---
id: ManagerChildWorkspaces
title: 'Fluent Manager Child Workspaces'
sidebar_label: 'Child workspaces'
displayed_sidebar: managerSideBar
---

Child workspaces have been introduced to allow users to create their separate workspaces to manage all types of resources: templates, data sources, data groups, and so on.

This feature is useful when you have a team or multiple teams working on different categories of templates and you want them to be separated. For example, if you have a team working on marketing templates and another team working on sales templates, you can create two child workspaces under the root workspace and assign users to work in the respective workspaces. Thus, each workspace will contain resources of the selected type, which will allow users of workspaces not to interfere with each other and concentrate on resources of a certain type.

Another example could be if you have a team working on a project for the United States and another team working on a project for Europe. You can create two child workspaces under the root workspace and assign each team to their respective workspace.

Child workspaces also make it easier to control access. You can assign different permissions to different child workspaces depending on your needs. In addition, users have access only to certain workspaces assigned by the administrator. Thus, resources that are stored in inaccessible workspaces will be protected from unwanted views.

Another benefit of child workspaces is that they allow you to manage your resources more efficiently. You can allocate resources based on the needs of each workspace. For example, you can connect multiple RESTful Engines to a workspace whose templates are used more often to generate documents, and attach only one RESTful Engine if that's enough for a particular workspace.

All in all, child workspaces are a powerful feature that allows you to manage your resources more effectively, keep them organized and work more productively.

## Child workspace creation

To be able to manage child workspaces user must have certain permissions. If we go to the `Settings → Users → Security roles` and click `Add role` we can choose which workspace permissions a user can have. In order for the user to just see and access `Child workspaces` settings option on the sidebar a `List workspace data` permission must be added. For child workspaces creation user will need `Add workspace` permission.

<p align="center">
   <img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.001.png').default} />;
</p>

User with `Global Administrator` role of the root workspace has the authority to manage all child workspaces for all users. User with `Administrator` role can create and manage only his own child workspaces. Users which have just `Template designer` role have no access to the child workspaces management.

To create child workspace go to `Settings → Child workspaces` in the root workspace and click `Create new workspace` button.

<p align="center">
   <img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.002.png').default} />;
</p>

Then you’ll be asked to provide child workspace name, alias and time zone: 

<p align="center">
   <img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.003.png').default} />;
</p>

And on the next step to provide a license:

<p align="center">
   <img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.004.png').default} />;
</p>

Each child workspace must have its own API instance, so on this step we should provide name and url of the instance.

<p align="center">
   <img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.005.png').default} />;
</p>

If user has several instances attached, he should choose one that will be connected to the child workspace development stage. 
After the successful connection of API instance we can finally finish our child workspace creation. 

<p align="center">
   <img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.006.png').default} />;
</p>

We can open our new child workspace as soon as it's created.

<p align="center">
   <img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.007.png').default} />;
</p>

If we don’t want to open it immediately, we can access it later through child workspace settings option `Open child workspace`

<p align="center">
   <img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.008.png').default} />;
</p>

Or by clicking on the main workspace name at the top of the page and choosing our child workspace: 

<p align="center">
   <img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.009.png').default} />;
</p>

## Add users to the child workspace

The user who created the child workspace automatically becomes a global administrator of this workspace. As was mentioned before, global administrator of the child workspace can fully manage this workspace. If we want other users to be able to manage some workspace, they must have `Update workspace data` permission in this workspace.
We can add users to the child workspace just as we did in the root workspace, by going to `Settings → Users list` and clicking `Add user` 

<p align="center">
   <img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.010.png').default} />;
</p>

Additionally, we can delegate users from the root workspace, by clicking corresponding option in the settings `Manage delegated users` in the root workspace. To delegete users from the root workspace user must have `Edit other users' workspace metadata` permission. 
Additional permissions can be assigned to the user in the root workspace in `Settings → Users → Security roles` setting by the global administrator.

<p align="center">
   <img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.011.png').default} />;
</p>

And then we can assign or unassign roles in the child workspace to the users from the root workspace. 

<p align="center">
   <img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.012.png').default} />;
</p>

## Delete child workspace

We can also delete child workspace by clicking `Delete child workspace` in the child workspace settings.

<p align="center">
   <img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.013.png').default} />;
</p>

If a child workspace contains resources of any type: templates, data sources, and so on, it cannot be deleted. In this case, a corresponding message will be shown.

<p align="center">
   <img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.014.png').default} />;
</p>

To delete such workspace user must clear all such resources from the workspace.
