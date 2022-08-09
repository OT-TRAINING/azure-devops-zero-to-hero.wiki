# Azure Classic Editor Pipelines

When we talk about DevOps tools be it Azure Devops, Jenkins, Travis-CI, GitHub Actions etc, build and release pipelines are the core or we can say heart of these tools.

Here in Azure Devops we can create Build Pipelines by two methods:
1. Classic Editor 
2. YAML Pipeline

Here in this lab we'll talk about Classic Editor and in the next lab we'll focus on the YAML Pipelines.

## Classic Editor Pipelines

The moment we create a new project and navigate to the pipelines section, we'll get an option to create a new pipeline

![image](https://user-images.githubusercontent.com/99440004/183754012-880edd5d-4403-4654-98fb-f5a66f25002e.png)

From the same dashboard we can segregate our pipelines on the basis of different folders

![image](https://user-images.githubusercontent.com/99440004/183754833-e45159e1-e877-44b1-87cc-d855d1d2f029.png)

![image](https://user-images.githubusercontent.com/99440004/183754662-d53e5b9b-dbc3-49f5-b01a-1454ca3a4c66.png)

We can also import an already existing pipeline but that must be in a JSON format. 

![image](https://user-images.githubusercontent.com/99440004/183755067-ca5ae6de-2338-4a42-9d6b-732e9cbca24f.png)

Or we can also manage the User & Group Security from the same dashboard

![image](https://user-images.githubusercontent.com/99440004/183755227-20bbb6ba-26c5-4a45-916f-12397aa6c44a.png)

But all this for some other time, for now let's directly move to the Classic Pipelines.

After clicking the Create Pipeline, we need to go to Use The Classic Editor option.

![image](https://user-images.githubusercontent.com/99440004/183757876-ef79fa29-ac6c-4f66-a708-76e1ee5babc8.png)

We necessarily need a repository for our pipelines be it GitHub, BitBucket, GitLab or Azure's own Repos.

![image](https://user-images.githubusercontent.com/99440004/183758049-52233a31-438d-421e-a413-f38cdaa87806.png)

For that while using any third party git repo other than Azure Repos we need to create a Service Connection or provide Username & Password or provide Personal Access Token depending on the Repo you use to authorize the repository with our Azure Devops.

![image](https://user-images.githubusercontent.com/99440004/183758996-a9816d1c-e39e-4531-b1c2-9b0944332691.png) 

![image](https://user-images.githubusercontent.com/99440004/183759229-6d4a6ced-c4e7-4520-908e-bf0ed5bfaa90.png) 

![image](https://user-images.githubusercontent.com/99440004/183759363-bbe734b1-5d52-478f-a15d-e0596f99abc8.png)

In this lab we'll go forward with Azure Repos. For that we need to necessarily initialize a repository, be it an empty repo.

![image](https://user-images.githubusercontent.com/99440004/183759739-fc7ca5af-815a-4f57-8e2f-038f0741f032.png)

Without that it won't enable the Continue option to move forward to next step. So let's first initialize a repository.

![image](https://user-images.githubusercontent.com/99440004/183759971-8ba4311b-63d9-400a-8c77-6e3c28b8e6f3.png)

![image](https://user-images.githubusercontent.com/99440004/183760056-7a281fe1-2d10-49ef-8f2b-a9f1655a38a7.png)

As we've initialize a repo in our Azure Repos, it'll automatically enable the Continue option

![image](https://user-images.githubusercontent.com/99440004/183760244-55686d1d-2d30-462e-9da5-b09643db310e.png)

After that we can either choose a pre-configured template for .Net, Docker Container, Maven etc depending on our objectives or go with Configuration As Code ie. YAML or start with an Empty Job.

![image](https://user-images.githubusercontent.com/99440004/183760736-6f730d9f-58ed-4c4b-8372-eca3f5c44943.png)

For example a Docker Container Job will look something like this

![image](https://user-images.githubusercontent.com/99440004/183761108-60fcf046-0985-4633-bc7f-3dfedc32ace4.png)

And most commonly used template to build for JAVA language applications ie. Maven Job will look like this

![image](https://user-images.githubusercontent.com/99440004/183761396-5bd82c62-78a9-401f-a8c9-02eca7eb628e.png)

Not to worry about the flexibility of the tasks, we can edit and even customize the steps as per our requirements. Slowly we'll go deeper into that too.

For now let's start from scratch ie. an Empty Job.

![image](https://user-images.githubusercontent.com/99440004/183761792-7638a985-b0b9-45d3-9571-3fa448177cdc.png)

Under the Tasks section the whole dashboard can be broadly divided into three parts:

1. Pipeline
2. Get sources
3. Agent Job 1

Other than that Variables, Triggers, Options & History. We'll later go into that too.

## Pipelines

![image](https://user-images.githubusercontent.com/99440004/183763533-81c5f4fd-fa7d-4a8d-8d8c-a3e662219b0f.png)

We can Name our pipeline and choose the Agent Pool & Agent for our pipeline.
Now what is this Agent and Agent Pool, right?

Till now we could have easily figured out that Azure Devops is a Software-as-a-Service (SaaS) and not Platform-as-a-Service (PaaS) unlike Jenkins. When comparing Azure Devops with Jenkins, Jenkins works on a Master-Slave or what we can better frame as a Master-Node architecture in today's world. Being a PaaS service, while setting up Jenkins it already has a server or agent where Jenkins User can run the commands in the background, that is identified as Master server. 

On the other hand when we talk about Azure Devops, being a SaaS it is not configured with an Agent or Node to run its commands in the background. That's why we need to provide the Azure Devops with a node or machine to work upon. Here in Azure Devops we call it Agent.

![image](https://user-images.githubusercontent.com/99440004/183765814-232b6ef5-1617-4fbe-940a-0de0e41aa553.png)

An Agent can be Self/Manually Configured or we can also use the Hosted Agents that lives for a short duration, till the completion of our pipeline job.

We'll learn how to configure a Self Hosted Agents further in our lab, but for now we'll use the Azure Hosted Agents. 
In Azure Devops we can configure any kind of Agent, from CentOS to Ubuntu to Windows and that too with different versions.

![image](https://user-images.githubusercontent.com/99440004/183766650-3124c221-4316-40c1-9889-2efef08ee9a0.png)

Let's use a Self Hosted Agent.

![image](https://user-images.githubusercontent.com/99440004/183773915-384b83e9-455f-4a85-a6b5-f61310644746.png)

## Getting Sources

![image](https://user-images.githubusercontent.com/99440004/183766814-8816a14d-63d6-4fba-938f-8de39403ccbe.png)

This part is just the 'git checkout' stage of Jenkins where we checkout the repo into our Agent.
We've already discussed how to configure the repository.

Other than that we get few more options to customize our checkout step

![image](https://user-images.githubusercontent.com/99440004/183767151-5697fa93-9f87-4b78-b9b4-bf333b581160.png)

From here we can choose the branch to build upon, Tag the Sources, Clean Workspace, Checkout Submodules and explore other options provided by Azure Devops.

## Agent Job 1

![image](https://user-images.githubusercontent.com/99440004/183767794-1343767f-0275-4e2b-827e-af7b0f861d13.png)

Now coming straight into our Steps part. Basically Agent Job 1 is just a Default name, it is the name of the job that we are going to create. We can create multiple jobs within a same pipeline. 

Azure Devops Pipeline is something like this:
A pipeline can have one or more Stage, a Stage contains one or more Jobs, Jobs can have few Steps and Steps holds Tasks.

- Pipeline
  - Stage1
    - Job1
      - Step1
        - Task1
        - Task2
      - Step2
        - Task1
        - Task2
        - Task3
    - Job2
      - Step1
        - Task1
        - Task2
  - Stage2
    - Job1
      - Step1
        - Task1
        - Task2
      - Step2
        - Task1
        - Task2
        - Task3

A job is a logical grouping of tasks that defines the runtime target on which the tasks will execute. An agent job executes tasks on an agent in an agent pool.
We can add an Agent Job & Agentless job in the same pipeline.

![image](https://user-images.githubusercontent.com/99440004/183769684-c3a218af-97bf-460c-b0fa-905d854d6b44.png)

Steps of an Agent Job will look like

![image](https://user-images.githubusercontent.com/99440004/183769918-00abb290-fa79-4c6a-94bd-a6b6fa91770f.png)

Whereas steps of an agentless job will look like

![image](https://user-images.githubusercontent.com/99440004/183770000-7d887308-0bce-459a-9cd6-8fb374d51aa6.png)

Now Let's add some steps into our Agent Job
Tasks are further categorized into Build, Utility, Test, Package, Deploy, Tool & Marketplace.

Marketplace in Azure Devops is somewhat like Plugins in Jenkins, just a bit easier and user friendly though!!

![image](https://user-images.githubusercontent.com/99440004/183770652-1cbe980a-fe30-41c5-b254-7d4963db3676.png)

We can configure new features in our pipelines according to our requirements using the marketplace section.

We can search for the steps as per our requirements and add the task into our pipeline.

![image](https://user-images.githubusercontent.com/99440004/183770938-92b6c70a-3c65-44e2-a236-9c6ffad2d728.png)

Different Tasks have different required configurations required to be filled.

![image](https://user-images.githubusercontent.com/99440004/183771450-4252be38-ed2d-4382-8ef1-b986183fa5b2.png)

![image](https://user-images.githubusercontent.com/99440004/183771519-b8c44de0-b661-47df-b43b-7fc4465c2d37.png)

![image](https://user-images.githubusercontent.com/99440004/183771575-514457cc-4863-4b9f-86f8-cab1ae8240b2.png)

![image](https://user-images.githubusercontent.com/99440004/183771610-5b44ec1a-a2ab-4366-9bf3-58315c4dc808.png)

Let's create a simple job to create a file, add some content into it and show its content.

![image](https://user-images.githubusercontent.com/99440004/183771737-a378a13f-92b1-4d2d-84ac-a06c4345597a.png)

We can either just save the pipeline or save and queue.

![image](https://user-images.githubusercontent.com/99440004/183771906-121a99a4-a336-4572-a812-b481e2cacdc7.png)

Let's save and queue the pipeline and run our job.

ADO again provides the option to Save Comment, Choose Agent configuration and the repo branch.

![image](https://user-images.githubusercontent.com/99440004/183773960-1e0ff9b7-a31a-4d3c-9fbd-6bac3aa6dae3.png)

After Save & Run.

![image](https://user-images.githubusercontent.com/99440004/183773789-02be941f-5d86-442c-885a-f1fd2b46a66c.png)

And that's how a successful pipeline job will look like

![image](https://user-images.githubusercontent.com/99440004/183774028-2fe06cc0-b875-492a-b6d6-f49d06db3574.png)

![image](https://user-images.githubusercontent.com/99440004/183774060-66d3151a-5ae5-4a1f-ae41-7101d4757c74.png)

![image](https://user-images.githubusercontent.com/99440004/183774108-f4dfd563-86d5-473d-b4f5-e9ea6612c46f.png)

![image](https://user-images.githubusercontent.com/99440004/183774152-fc498bfc-e0ff-414b-a959-c367234c295b.png)

![image](https://user-images.githubusercontent.com/99440004/183774183-5184fcf6-5bc6-41e3-98bd-19f0c2985470.png)

![image](https://user-images.githubusercontent.com/99440004/183774226-e2266dee-678a-4fa2-9b16-72529a0c4b7c.png)

![image](https://user-images.githubusercontent.com/99440004/183774249-b632d94d-d660-461e-b775-e16eaaff5e91.png)



