# User & Group Management in Azure Devops.

You must have wondered until now that how to add a user into our Azure Devops Organization. Here in this lab we will learn how to grant the access to a user into our organization or projects and add grant access on the basis of Groups.

First of all we need to know that the user must be added into your Azure Active Directory. 

Let's first create a user into our Azure Active Directory.

![image](https://user-images.githubusercontent.com/99440004/185637938-a5dd749d-23ca-45b2-b39e-7988c57f92c6.png)

![image](https://user-images.githubusercontent.com/99440004/185637657-35a4584c-14ce-4e20-91b3-3b4444e58cf1.png)

After accepting the invitation and following up with the OTP your email id will be registered into your Azure Active Directory.

![image](https://user-images.githubusercontent.com/99440004/185639138-09ecafb3-69fd-4d64-ae31-feb0702753bf.png)

Now we will also provide the Global Administrator and Azure DevOps administrator to our newly added user.

![image](https://user-images.githubusercontent.com/99440004/185639601-3b41fbc7-3691-4d35-861d-18c51236cb91.png)

Now we'll go into or our Azure Devops Portal and go to the Invite section.

![image](https://user-images.githubusercontent.com/99440004/185639983-22a4f2fd-b1ca-4153-8f8a-c7caf3f0e326.png)

And the email id of the user and click Add.

![image](https://user-images.githubusercontent.com/99440004/185640252-d47e3574-b4a1-4dec-bdbd-ff203f4ae555.png)

A successful notification will look like this.

![image](https://user-images.githubusercontent.com/99440004/185640505-cfe41a9d-2880-4fe6-a76b-25e117352e2a.png)

Then you'll again get an email notification, using that join the organization.

![image](https://user-images.githubusercontent.com/99440004/185641087-367f0ce1-0375-4a0e-9d6f-be8d4b3b1cd1.png)

As a confirmation you can view your users in your organization home page.

![image](https://user-images.githubusercontent.com/99440004/185642318-9f0a68f4-01e1-41d4-a254-79f75b7e1460.png)

You can also view your users list from your Azure boards.

![image](https://user-images.githubusercontent.com/99440004/185643848-df5df2ec-184c-4885-962d-86ebeb3480f9.png)

Now let's go to project settings and play with groups.

![image](https://user-images.githubusercontent.com/99440004/185645806-4796f1a2-3adf-4855-ba32-9ed2c7aa710e.png)

![image](https://user-images.githubusercontent.com/99440004/185645975-675000e4-5fe1-4ce1-adc0-16796f50adeb.png)

There will be some default groups that will be create with some default permissions.

![image](https://user-images.githubusercontent.com/99440004/185647362-8f0e5563-6b9b-4e88-9909-5f2501013927.png)

For example a Readers group will only have the access of view.

![image](https://user-images.githubusercontent.com/99440004/185647689-24d307fe-5d3e-4233-8f93-ed0bc1dcb2dd.png)

![image](https://user-images.githubusercontent.com/99440004/185647746-c3814cc4-5d34-466c-9c34-6db67478558f.png)

Now let's create a new group and add our new user into that group.

Go to New Group.

![image](https://user-images.githubusercontent.com/99440004/185647951-bdcd757d-d81a-4c05-bdcf-5193e13a02eb.png)

![image](https://user-images.githubusercontent.com/99440004/185648215-3404fe3c-8e0b-4b92-b149-4322420a7f35.png)

Now add few members and groups into the same groups and click create.

![image](https://user-images.githubusercontent.com/99440004/185648626-6f553a2a-9c88-4a3f-8d1e-ea6cc0bf8161.png)

Now let's give permissions to our custom group.

![image](https://user-images.githubusercontent.com/99440004/185649254-1a2c552d-6a14-4dfa-8ea9-634bc851eaf8.png)

We can also directly go into our Users portal and assign them the group.

![image](https://user-images.githubusercontent.com/99440004/185649779-899a38a7-8784-40a1-a833-937ccb94f23b.png)

As you can see that after assigning the group to the user it's permissions will automatically upgrade to Inherited. 

![image](https://user-images.githubusercontent.com/99440004/185650184-3235318e-c260-440b-b5d1-49d751591ee4.png)

And that's how we can further manage the User and Groups in Azure Devops.