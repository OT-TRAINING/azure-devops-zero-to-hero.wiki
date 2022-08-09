# Azure YAML Pipelines

Just as the Classic Editor using Azure Devops we can also use the YAML pipelines.

YAML Pipeline is almost same as the Classic Editor pipeline and fulfil the same purpose only additional feature is you can edit the pipeline in UI as well as CLI simultaneously. Also you can visualize the whole pipeline in a single window which at time is more preferable than scrolling through different tasks.

![image](https://user-images.githubusercontent.com/99440004/183775865-3a52d05b-40c1-4323-ab29-8de9929d350c.png)

Here instead of choosing Classic Editor we'll go directly with choosing or code repository

![image](https://user-images.githubusercontent.com/99440004/183775995-d9da92de-bd44-4513-b86d-8c15ca06b4f0.png)

We can also go with other Git repositories that we've already discussed in our previous lab. In this lab we'll go with Azure Repos.

![image](https://user-images.githubusercontent.com/99440004/183776366-7b8ac599-a74b-4ffa-8a02-0487cd1f441e.png)

Here we'll go with a starter pipeline, though we can also use pre-configured templates as discussed in our previous lab.

Just for an example, a Maven pipeline will look like

![image](https://user-images.githubusercontent.com/99440004/183776839-140e102f-d344-4d0a-bfc6-50cf9c590daf.png)

And a starter pipeline will look like

![image](https://user-images.githubusercontent.com/99440004/183776994-09395721-9f41-4184-8650-94339d9c1152.png)

A YAML Pipeline will have 

## 1. Trigger

Trigger will represent the branch name, it can have one or more branch name

## 2. Pool

As we have discussed earlier Pool will indicate the Agent Pool Name that is Microsoft Hosted Agent or Self Hosted Agents.

## 3. Steps

Steps of our pipeline. Steps further contains more the arguments required as per its type.

Though we can further integrate all these components in our pipeline but let's keep it simple for this time and discuss other components in other labs where we will deep dive into the YAML pipelines. 

![image](https://user-images.githubusercontent.com/99440004/183777750-401d809e-bc63-4cc5-9630-dd89fe09b4f2.png)

Actually there's nothing scary about these YAML pipelines. It can go as easy as the Classic Editor when we use Assistant.

![image](https://user-images.githubusercontent.com/99440004/183778298-353d2a78-af6b-4bf9-85d5-7578c76e0949.png)

![image](https://user-images.githubusercontent.com/99440004/183778316-bc9c667b-fd50-46d9-93d1-cf02223eae92.png)

Now using the YAML pipeline let's build the same job that we've build earlier in our labs.
Simply search for bash in Assistant.

![image](https://user-images.githubusercontent.com/99440004/183778443-2ba03b83-9d1a-46ac-93b1-63a6264f68c7.png)

Add the commands that we want to execute and add the task.

![image](https://user-images.githubusercontent.com/99440004/183778618-f6c33d0c-7105-4a50-aab4-5596b13c85a1.png)

Similarly we can add more steps or tasks into our YAML Pipeline using assistant or directly using CLI

![image](https://user-images.githubusercontent.com/99440004/183779240-19d44e29-6df4-4f77-a5f2-d8093c6013a0.png)

Let's Save & Run our first YAML Pipeline

![image](https://user-images.githubusercontent.com/99440004/183779284-bedc2e49-2d1d-4fa7-9f6a-5cccad422d5d.png)

![image](https://user-images.githubusercontent.com/99440004/183779356-52855a46-df2b-415b-b00c-efa82fee2b64.png)

As we can see the output of successful completion of our pipeline is going to be same as the Classic Editor's output.

![image](https://user-images.githubusercontent.com/99440004/183779526-7f9f9aa0-b7ca-4a32-86fb-37934be8ced2.png)

![image](https://user-images.githubusercontent.com/99440004/183779573-4513a40f-080f-418a-bc73-7766d7f83956.png)

![image](https://user-images.githubusercontent.com/99440004/183779592-7db9126d-4186-438c-83bb-08327e729c0a.png)
