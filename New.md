---
id: ManagerPromotionPath
title: 'Fluent Manager Promotion path'
sidebar_label: 'Promotion path'
displayed_sidebar: managerSideBar
---

Promotion path is a feature that enables users to organize their templates and instances according to their own criteria and preferences. It allows users to create custom stages and assign templates to each stage. This way, users can easily group and manage their templates based on different factors, such as production readiness, geographic location, target audience, etc.

Let’s say we’re working on a set of templates and some of them are still in development process and others are ready for production. To distinguish between those templates we can add first ones to Development and the rest to Production stages respectively.
Each stage has its own set of instances, which are isolated from each other. This means that users can perform different tasks and experiments on different stages without affecting the performance or functionality of the other stages. Promotion path also facilitates the transfer of templates from one stage to another, as well as the synchronization of instances across stages. By using promotion path, users can manage their templates and instances more flexibly and conveniently.

## Promotion path creation

Settings for promotion path creation can be found under `Settings → Instances → Promotion path`

![](5c635263-cde0-4653-9dee-c339f85cac16.001.png)

Each workspace must have at least one stage, so default stage is created automatically for each workspace. And the instance we’ve connected during workspace creation is added to the default stage. We can also see, that `Add instances +` option is disabled on this stage, because default stage can have only one instance.

We can create as much stages as we want, but first we need to check if we have enough instances and add new ones if necessary. This can be done from `Settings → Instances → API instances`

![](5c635263-cde0-4653-9dee-c339f85cac16.002.png)

We can see the instances that we have connected to our workspace in the table. Each instance has a `Promotion path` column that shows which stage it belongs to. If the `Promotion path` column is empty, then the instance doesn’t belong to any stage. We can connect as many instances as we want by clicking `Connect instance +`. Then we need to enter the instance name and API URL.


![](5c635263-cde0-4653-9dee-c339f85cac16.003.png)

Once we have connected the instances that we need, we can create new stages to organize them. To do this, we can go to the `Promotion path` page and click `Add stage +`. This will open a dialog where we can name our new stage and choose which instances to include in it.

![](5c635263-cde0-4653-9dee-c339f85cac16.004.png)

We only need to enter the name of our new stage and click `Create`. This will create a new stage with no instances in it.

![](5c635263-cde0-4653-9dee-c339f85cac16.005.png)

As stages cannot be empty we must add at least one instance to our new stage. We can do this by clicking `Add instance +` button.

![](5c635263-cde0-4653-9dee-c339f85cac16.006.png)

Here we can choose from our connected instances, but note that we can’t select an instance that has already been added to the another stage.

![](5c635263-cde0-4653-9dee-c339f85cac16.007.png)

![](5c635263-cde0-4653-9dee-c339f85cac16.008.png)

Unlike the default stage, we can add multiple instances to our new stage. This can help us distribute the workload if we want.

![](5c635263-cde0-4653-9dee-c339f85cac16.009.png)

## Promoting templates to stages

Each template after being imported is added to the default development stage. We can see that on template page under the title `Deployed versions`

![](5c635263-cde0-4653-9dee-c339f85cac16.010.png)

To see the detailed history of template versions we can go to the `Version history` on the left sidebar. 

![](5c635263-cde0-4653-9dee-c339f85cac16.011.png)

If we want to move some specific template version to some stage, we can click the three dots on the right side of the bar and choose the `Promote version` option.

![](5c635263-cde0-4653-9dee-c339f85cac16.012.png)

Then we will be asked to choose a stage

![](5c635263-cde0-4653-9dee-c339f85cac16.013.png)

After we choose a stage we can see that the `Deployment status` of the template changed accordingly.

![](5c635263-cde0-4653-9dee-c339f85cac16.014.png)

When we promote template to a stage, it is being deployed to all instances on this particular stage. And our template is now available for preview generation on these engines.
To return our template back to the default stage, we can simply promote it back to the Development stage.

Let's assume we have first version of a template on default stage and the second version on another stage, for example let's call it Production stage.

![](5c635263-cde0-4653-9dee-c339f85cac16.014.png)

If we to promote first version from Development to Production stage we will see that the second version of a template that has already been on Production stage moved to Development stage. 

![](5c635263-cde0-4653-9dee-c339f85cac16.016.png)
