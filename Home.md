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

Users with `Global Administrator` and `Administrator` roles have the authority to create child workspaces. If we want a user with custom role to be able to create new workspaces, this role must contain `Add workspace` permission in `Workspace permissions`.

img

To create child workspace go to `Settings → Child workspaces.` in the root workspace and click `Create new workspace.` button.

img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.001.png').default}

Then you’ll be asked to provide child workspace name, alias and time zone: 

img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.002.png').default}

And on the next step to provide a license:

img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.003.png').default}

Each child workspace must have its own API instance, so here we should provide its name and url on this step.

img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.004.png').default}

If user has several instances attached, he should choose one that will be connected to the child workspace development stage. 
After the successful connection of API instance we can finally finish our child workspace creation. 

img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.005.png').default}

We can open our new child workspace as soon as its created.

img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.006.png').default}

If we don’t want to open it immediately, we can access it later through child workspace settings option `Open child workspace.`

img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.007.png').default}

Or by clicking on the main workspace name at the top of the page and choosing our child workspace: 

img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.008.png').default}

## Add users to the child workspace

The user who created the child workspace automatically becomes a global administrator of this workspace. We can add users to the child workspace just as we did in the root workspace, by going to `Settings → Users list.` and clicking `Add user.` 

img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.009.png').default}

Additionally, we can delegate users from the root workspace, by clicking corresponding option in the settings `Manage delegated users.` in the root workspace.

img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.010.png').default}

And then we can assign or unassign roles in the child workspace to the users from the root workspace. 

img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.011.png').default}

## Delete child workspace

We can also delete child workspace by clicking `Delete child workspace.` in the child workspace settings.

img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.012.png').default}

If a child workspace contains resources of any type: templates, data sources, and so on, it cannot be deleted. In this case, a corresponding message will be shown.

img src={require('./265fed61-26ee-44fd-b444-30e9e581410a.013.png').default}

To delete such workspace user must clear all such resources from workspace.
