---
id: ManagerPromotionPath
title: 'Fluent Manager Promotion path'
sidebar_label: 'Promotion path'
displayed_sidebar: managerSideBar
---

Promotion path allows users to efficiently manage their templates and instances.

Let’s say we’re working on a set of templates, some of them are still in development process and others are ready for production. To distinguish between those templates we can add first ones to Development and the rest to Production stages respectively. Each stage has their own instances, so by adding templates to different stages we’re also separating workload between instances. 

## Promotion path creation

Settings for promotion path creation can be found under Settings *→* Instances *→* Promotion path

![A screenshot of a computer

Description automatically generated](Aspose.Words.5c635263-cde0-4653-9dee-c339f85cac16.001.png)

Each workspace must have at least one stage, so default stage is created automatically for each workspace. And the instance we’ve connected during workspace creation is added to the default stage. We can also see, that Add instances + option is disabled on this stage, because default stage can have only one instance.

We can create as much stages as we want, but first we need to check if we have enough instances and add new ones if necessary. This can be done from Settings *→* Instances *→* API instances

![A screenshot of a computer

Description automatically generated](Aspose.Words.5c635263-cde0-4653-9dee-c339f85cac16.002.png)

We have here two instances and we can see that the second one has already been added to the Development stage as it’s marked in Promotion path position bar. We can add more instances by clicking Connect instance + button. After that we will be required to provide instance name and instance API URL.

![A screenshot of a computer

Description automatically generated](Aspose.Words.5c635263-cde0-4653-9dee-c339f85cac16.003.png)

After we have enough instances we can create new stages, this can be done by pressing Add stage + button on Promotion path page. 

![A screenshot of a computer

Description automatically generated](Aspose.Words.5c635263-cde0-4653-9dee-c339f85cac16.004.png)

We will be asked to provide only stage name and then the instance will be created. 

![A screenshot of a video

Description automatically generated](Aspose.Words.5c635263-cde0-4653-9dee-c339f85cac16.005.png)

As stages cannot be empty we must add at least one instance to our new Production stage. We can do this by clicking Add instance + button.

![A screenshot of a computer

Description automatically generated](Aspose.Words.5c635263-cde0-4653-9dee-c339f85cac16.006.png)

Here we can choose from our connected instances but note that we can’t select an instance that already has been on other stage.

![A screenshot of a computer

Description automatically generated](Aspose.Words.5c635263-cde0-4653-9dee-c339f85cac16.007.png)

![A screenshot of a computer

Description automatically generated](Aspose.Words.5c635263-cde0-4653-9dee-c339f85cac16.008.png)

As it’s not a default stage we can add more than one instance to it.

![A white background with black lines

Description automatically generated](Aspose.Words.5c635263-cde0-4653-9dee-c339f85cac16.009.png)
## Promoting templates to stages

Each template after being imported is added to the default development stage. We can see that on template page under the title Deployed versions

![A screenshot of a computer

Description automatically generated](Aspose.Words.5c635263-cde0-4653-9dee-c339f85cac16.010.png)

To see the detailed history of template versions we can go to the Version history on the left sidebar. 

![A screenshot of a computer

Description automatically generated](Aspose.Words.5c635263-cde0-4653-9dee-c339f85cac16.011.png)

To promote template on the next stage click three dots on the right bar and choose Promote version option.

![A screenshot of a computer

Description automatically generated](Aspose.Words.5c635263-cde0-4653-9dee-c339f85cac16.012.png)

Then we will be asked to choose a stage

![A white rectangular object with a blue line

Description automatically generated](Aspose.Words.5c635263-cde0-4653-9dee-c339f85cac16.013.png)

After we choose a stage we can see that the Deployment status of the template changed accordingly.

![A screenshot of a computer

Description automatically generated](Aspose.Words.5c635263-cde0-4653-9dee-c339f85cac16.014.png)

We can also rollback a version of the template by choosing Roll back to version option.

![A screenshot of a computer

Description automatically generated](Aspose.Words.5c635263-cde0-4653-9dee-c339f85cac16.015.png)

We now have two versions of the template: the first one on Production stage and the second on the Development stage. 

![A screenshot of a computer

Description automatically generated](Aspose.Words.5c635263-cde0-4653-9dee-c339f85cac16.016.png)
