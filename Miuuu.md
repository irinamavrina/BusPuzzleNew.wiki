---
id: ManagerRestApi
title: 'Fluent Manager REST API'
sidebar_label: 'REST API'
displayed_sidebar: managerSideBar
---

After deploying Fluent Manager locally, you can explore it using UI part, but sometimes we need to test its functionality using REST API and here is shown how to do that.

## How to find REST API

Fluent Manager REST API is located at `http://localhost:{port}/api/swagger-ui/index.html`, where `{port}` is a port on which frontend container runs (by default it’s port 80, unless you defined another in docker-compose.yml file during deployment). Swagger API can be accessed after application is deployed.

![](Aspose.Words.3f6718ed-8891-4588-a388-e2fb6b8b7db1.001.png)


## Authorize in REST API

In order to make requests to the backend part you’ll need to authorize, this can be done by pressing `Authorize` button on the right side of the screen.

![](Aspose.Words.3f6718ed-8891-4588-a388-e2fb6b8b7db1.002.png)

You can either provide username and password (for example those, which you’ve provided during application deployment) or authentication token.

Once we’ve authorized, all the lock icons now are in a closed state. 

![](Aspose.Words.3f6718ed-8891-4588-a388-e2fb6b8b7db1.003.png)

## Explore REST API

All the documented requests are grouped by theirs APIs, here we have:

**Labels** – `custom label API`

**template** – `Templates API`

**authentication** – `authentication API`

**options** – `options API`

**permission** – `permission API`

**admin email** – `test email API`

**instance** – `instance API`

**data group** – `data group API`

**workspace** – `workspace API`

**token** – `token API`

**folders** – `Folders API`

**data source** – `data source API`

**motto** – `server motto API`

**Actuator** – `Monitor and interact`

**role** – `role API`

**user** – `user API`

**customization** – `account look and feel API`

**sso** – `SSO API`

And now we will try out actual request sending, let’s suppose that we want to create new user. For that we will go to the user API. This can be done by typing user API name in the search bar `http://localhost/api/swagger-ui/index.html#/user` and then click on the `Create user request`.

![](Aspose.Words.3f6718ed-8891-4588-a388-e2fb6b8b7db1.004.png)

Here we see the requested parameters for user creation: workspace name (note, that it should necessarily be encoded with Base64) and the example of a request body which includes different fields.

We can also press `Schema` (next to `Example value |` ) and see which DTO corresponds with this request body and all types of its fields and possible values in case of ENUMs. 

![](Aspose.Words.3f6718ed-8891-4588-a388-e2fb6b8b7db1.005.png)

![](Aspose.Words.3f6718ed-8891-4588-a388-e2fb6b8b7db1.006.png)

The list of all the schemas is provided at the end of a documentation. 

![](Aspose.Words.3f6718ed-8891-4588-a388-e2fb6b8b7db1.007.png)

Also we are provided with the list of all possible responses which can be returned after user creation request.

![](Aspose.Words.3f6718ed-8891-4588-a388-e2fb6b8b7db1.008.png)

To send the request we need to click the button `Try it out` and then to provide necessary info to all input fields, which have become editable. 

![](Aspose.Words.3f6718ed-8891-4588-a388-e2fb6b8b7db1.009.png)

When fields are filled, but for some reason you need to reset the field's state to the origin - just click `Reset` button.

![](Aspose.Words.3f6718ed-8891-4588-a388-e2fb6b8b7db1.010.png)

And here we see that our user has been created successfully, along with response body and response headers we are provided with the according curl request.

![](Aspose.Words.3f6718ed-8891-4588-a388-e2fb6b8b7db1.011.png)
