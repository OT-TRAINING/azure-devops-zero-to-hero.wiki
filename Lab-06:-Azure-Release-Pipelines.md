# Releases Pipelines

Till now we have explored the Build Pipelines and its types in our previous labs. In this lab we are going to explore the release or deploy pipeline in Azure Devops.

The beauty of Azure Devops is that it provides different pipelines for Build and Release jobs. 

In this lab we will proceed in continuation of our previous pipelines, publish an artifact, copy it in our Deployment Agent Pool, make some changes in the file and deploy it.

Let's first publish an artifact in our build pipeline.

Add a task to publish artifact.

![image](https://user-images.githubusercontent.com/99440004/183795765-2464e80a-c9fc-44c1-8eed-6af29bec445b.png)

Configure it.

![image](https://user-images.githubusercontent.com/99440004/183796729-426e75e1-9396-4f25-8c1b-abcceed53092.png)
 
Now let's save and run our pipeline.

![image](https://user-images.githubusercontent.com/99440004/183796902-ffe147d1-9115-4fa6-a5e0-cb88d52da7bc.png)

This will generate an artifact named drop.

![image](https://user-images.githubusercontent.com/99440004/183796980-1c3be5c2-15aa-4583-bd32-0e3931596af1.png)

![image](https://user-images.githubusercontent.com/99440004/183797026-c98b2d79-34ad-4878-96e3-89bf21ead69e.png)

Now let's move to Release Pipelines.

![image](https://user-images.githubusercontent.com/99440004/183793528-86cdd713-59bf-4ea0-ab07-c470409c5648.png)

We will start with an Empty Job.

![image](https://user-images.githubusercontent.com/99440004/183793619-02ce6054-314c-4d3c-88df-4a7eb6612017.png)

![image](https://user-images.githubusercontent.com/99440004/183793670-1221ec78-ddc3-47b3-ab69-42e4d39a387a.png)

Then go to Add Artifact and fill the following details like Build Pipeline Name, Default Version and Source Alias and then click the Add button.

![image](https://user-images.githubusercontent.com/99440004/183797586-b9a56c3a-a59d-475e-a28f-d57a367241e2.png)

Then move to Stage 1 and configure the task.

![image](https://user-images.githubusercontent.com/99440004/183797731-33e915f3-6656-44fc-a446-19140b30d2f6.png)

Select the release agent pool.

Just for the simplicity of pipeline, we will use bash commands.

Rename the file name file.txt as index.html

![image](https://user-images.githubusercontent.com/99440004/183799645-93e241c7-39f7-4e34-b28a-903f55de1576.png)

Rename the old file as old-index.html

![image](https://user-images.githubusercontent.com/99440004/183801201-9b2028dc-ba26-4162-ad3c-a681c64b225e.png)

Copy index.html into /var/www/html

![image](https://user-images.githubusercontent.com/99440004/183799879-306730e3-4501-45f9-bee7-3d4f4f4f6d32.png)

Restarted our nginx service

![image](https://user-images.githubusercontent.com/99440004/183799942-2b38d8b0-c546-437a-abe2-4ad7505946a0.png)

Curl Localhost:80

![image](https://user-images.githubusercontent.com/99440004/183799995-b794db57-c2e7-4330-bd7b-db0ccff48a6f.png)

Now let's save the pipeline and create the release

![image](https://user-images.githubusercontent.com/99440004/183800084-30025ea5-f837-4692-a2bc-f8b4a0a7e502.png)

Now go to release to see the logs

![image](https://user-images.githubusercontent.com/99440004/183800156-f5b7d3e3-9285-4854-938f-0a7dd14a7188.png)

![image](https://user-images.githubusercontent.com/99440004/183800294-6624c650-1ab6-4174-94be-d0ce9860170b.png)

![image](https://user-images.githubusercontent.com/99440004/183800357-9cff5e48-3efb-4c88-949b-776e378009c8.png)

![image](https://user-images.githubusercontent.com/99440004/183800424-ac2b925f-6e3e-4e35-9a9f-136e222f84f9.png)

![image](https://user-images.githubusercontent.com/99440004/183800474-b3ff5350-df64-4429-8b7c-10c3220cee8f.png)

![image](https://user-images.githubusercontent.com/99440004/183800509-9126d531-05a4-4f5a-9e93-f1f79544d885.png)

![image](https://user-images.githubusercontent.com/99440004/183800548-a3e52d70-5d07-49e5-a54f-2abbde2a87fe.png)

![image](https://user-images.githubusercontent.com/99440004/183800575-08674b9a-d432-4cf2-b6e8-78cfde9df192.png)

![image](https://user-images.githubusercontent.com/99440004/183800604-c813fc3d-1b58-4a0f-8b8a-f1449a82b277.png)

You might have guessed it by now that we don't have yet configured for Continuous Integration.

For that we'll go back to our Build pipeline and check the Enable continuous integration box under Triggers. Which will trigger the Build Pipeline after every new pushed changes in the parent repo.

![image](https://user-images.githubusercontent.com/99440004/183801500-e3be9ab6-a86c-4714-a5e4-97b9ff4a004c.png)

Along with that go to Artifact Triggers option  and enable the Continuous Deployment Trigger.

![image](https://user-images.githubusercontent.com/99440004/183801984-1b1c2b93-0bf8-4b14-9d60-ed7aa32dbbc7.png)

After this our Release pipeline will get triggered after every new and successful build.