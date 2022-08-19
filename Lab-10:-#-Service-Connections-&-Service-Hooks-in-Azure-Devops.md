# Service Connections & Service Hooks in Azure Devops

You can create a connection from Azure Pipelines to external and remote services for executing tasks in a job. Once you establish a connection, you can view, edit, and add security to the service connection.

Service hooks let you run tasks on other services when events happen in your project in Azure DevOps. For example, create a card in Trello when a work item is created or send a push notification to your team's mobile devices when a build fails. You can also use service hooks in custom apps and services as a more efficient way to drive activities when events happen in your projects.

In other words when you use the Subscriptions REST APIs, you can programmatically create a subscription that performs an action on an external (consumer) service when a specific event occurs in a project. For example, you can create a subscription to notify your service when a build fails.

In this lab let's perform a simple task in which we'll create a file using azure devops and then copy that file into our Azure Account using Service connection and then trigger a notification over slack about the status of our pipeline using Service Hooks.

For that let's first create a blob container in our storage account.

![image](https://user-images.githubusercontent.com/99440004/185682841-7587a4c0-137a-4080-bc58-16b4d63325c5.png)

Now let's create a simple pipeline.

![image](https://user-images.githubusercontent.com/99440004/185708610-ef3103d7-eb05-4245-933f-27743e4cb750.png)

![image](https://user-images.githubusercontent.com/99440004/185708690-f2417e47-3faa-4f98-8aac-2e3118c5ab13.png)

Let's create a Service Connection using pipeline task.
After providing the azure subscription details you need to authorize your subscription.

![image](https://user-images.githubusercontent.com/99440004/185709087-471d5172-faa7-4f7b-8b28-27d560d9ecfb.png)

And then publish the artifact.

![image](https://user-images.githubusercontent.com/99440004/185708774-40b1a423-8106-4145-82e7-30075d256f30.png)

Let's save and run our pipeline.

![image](https://user-images.githubusercontent.com/99440004/185709420-6460e977-f4a8-409c-93c3-5670ac314ac0.png)

![image](https://user-images.githubusercontent.com/99440004/185709382-a23085ed-3990-49d1-82b1-285954ce1908.png)

![image](https://user-images.githubusercontent.com/99440004/185709475-66456667-38a1-4ca4-ab36-8de93b6490a6.png)

![image](https://user-images.githubusercontent.com/99440004/185709556-79f92799-24f9-4ff0-9f8b-ee038f8738e2.png)

Here is how we successfully copy a file into our blob storage using Azure Devops Pipelines and Service Connections.

We can also create a Service connection for multiple services from using settings.

![image](https://user-images.githubusercontent.com/99440004/185709852-499c8668-8e9f-4678-990d-6531aa081a92.png)

![image](https://user-images.githubusercontent.com/99440004/185709916-a2439080-5684-4c5a-86d4-52c0b0b8a097.png)

![image](https://user-images.githubusercontent.com/99440004/185709942-8e6d8f92-7812-4e56-8516-0b0d7748eaf7.png)

![image](https://user-images.githubusercontent.com/99440004/185709973-9251749d-6263-4e6d-8a9b-c1f65ddd6e67.png)

After clicking Next.

![image](https://user-images.githubusercontent.com/99440004/185710010-a9a74c35-715e-4de0-9143-00116d47bc29.png)

![image](https://user-images.githubusercontent.com/99440004/185710153-79ffaeb1-af83-4f8f-a8c8-ef5919a0358b.png)

And that's how we create service connections from our Project Settings and use them into our pipelines.

![image](https://user-images.githubusercontent.com/99440004/185710340-95270a93-b265-46ec-94d1-b86128db20c8.png)

Now let's configure our pipeline for Slack Notifications.
In our same pipeline we will search for a slack task.

![image](https://user-images.githubusercontent.com/99440004/185710495-e367b2ac-c55b-44db-9e22-6e558fb3da00.png)

Let's get the extension from Azure Marketplace.

![image](https://user-images.githubusercontent.com/99440004/185710614-cc1f5da1-9f53-4df0-a01d-83d52fc5ddb9.png)

![image](https://user-images.githubusercontent.com/99440004/185710685-da427e5f-2f22-4ab3-88fb-047063d6ebba.png)

![image](https://user-images.githubusercontent.com/99440004/185710702-34d08b5b-8da2-41c8-a3d0-8a95c7140f43.png)

After following above tasks you'll find out that the task we looked for is no longer in the Marketplace section.

![image](https://user-images.githubusercontent.com/99440004/185710800-2b6229a9-51eb-4fec-a897-fbabb8882f62.png)

