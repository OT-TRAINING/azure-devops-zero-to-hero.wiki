# Azure Artifact

Let's assume of a scenario in which we build an war file artifact using maven and now we would like to directly deploy it using Azure Devops Release Pipeline or let's say there is any html file in our system and we'd like to publish it into our webserver using Azure Devops Release Pipeline. In that case the artifact must be published into our Azure Devops Portal so that we can download it using pipeline into our deployment servers and publish it.

Here's when Azure Devops comes into picture. Using the Artifact feature of Azure Devops we can publish the artifact stored from our local system into Azure Artifacts by following simple steps. Azure Artifacts also provides the support to maintain the multiple versions of our artifact.

Let's find out how its done.

Go to Create Feed we can also continue into the same panel.

![image](https://user-images.githubusercontent.com/99440004/184908584-aa591fd3-950c-472b-8e00-603e8a1b7326.png)

We can also restrict the Visibility of our artifact to limited people or groups or organization.

![image](https://user-images.githubusercontent.com/99440004/184908867-8a1204eb-e368-49a1-8822-39068a73aed9.png)

Now go to Connect To Feed and from there we can see multiple options or multiple types of artifacts that we can publish into our antifactory.

![image](https://user-images.githubusercontent.com/99440004/184909307-c49809ff-9298-4ab0-b4ee-82b34481266b.png)

In this lab we will publish a an artifact using Universal Packages link but for understanding purpose let's have a look at the Maven Package.

![image](https://user-images.githubusercontent.com/99440004/184909684-73fa2ec9-bfce-449c-98c6-bf45cf197686.png)

![image](https://user-images.githubusercontent.com/99440004/184910256-58f5f51b-23e1-4a50-ac4b-9a3c8d626b7b.png)

We can publish a Maven Build artifact after making some changes to pox.xml and setting.xml files and after running mvn build and mvn deploy command with the help of PAT token.

Now let's publish an Universal Package.

![image](https://user-images.githubusercontent.com/99440004/184910797-7223a986-dcb5-4a27-9ca7-67e039e5475f.png)

Click to Get The Tools option and follow the commands.

![image](https://user-images.githubusercontent.com/99440004/184911221-1d5e2fda-798b-4ce9-8adb-40937921e67f.png)

To download Azure CLI we can use following commands.

`sudo apt-get update`

`sudo apt-get install ca-certificates curl apt-transport-https lsb-release gnupg -y`

`curl -sL https://packages.microsoft.com/keys/microsoft.asc |
    gpg --dearmor |
    sudo tee /etc/apt/trusted.gpg.d/microsoft.gpg > /dev/null`

`AZ_REPO=$(lsb_release -cs)
echo "deb [arch=amd64] https://packages.microsoft.com/repos/azure-cli/ $AZ_REPO main" |
    sudo tee /etc/apt/sources.list.d/azure-cli.list`

`sudo apt-get update`

`sudo apt-get install azure-cli -y`

`az login`

![image](https://user-images.githubusercontent.com/99440004/184912760-eea11c93-1734-4b40-876a-aa1c9f3c1993.png)

![image](https://user-images.githubusercontent.com/99440004/184912910-c9f82b32-d751-4d33-916a-c9655e3e9172.png)

As we have already logged in using `az login` command that's why we don't need to login into our azure devops account using PAT token. 
Just in case you don't have an active Azure Account, you need to login into you Azure Devops Account after generating an PAT token.

![image](https://user-images.githubusercontent.com/99440004/184913676-b108b627-51a9-48d9-b562-e3b381ae75d7.png)

You need to provide Read & Write access to Packaging scope in your PAT Token and then copy and paste it to some safe file.

![image](https://user-images.githubusercontent.com/99440004/184913977-264d5a97-6fc1-4320-9432-eaba02460cdb.png)

Now we can download as well as publish artifacts.

![image](https://user-images.githubusercontent.com/99440004/184914266-789acf72-19d8-40ba-8996-51b0ab691cc0.png)

Let's create a sample index.html page and deploy it using Nginx.

![image](https://user-images.githubusercontent.com/99440004/184960976-f30cf0af-e6c1-46c3-bb1a-1696842a3e89.png)

![image](https://user-images.githubusercontent.com/99440004/184961580-ca04c2f3-8458-400f-ad07-6260a9e6b5ed.png)

We can further make a few changes into our file and then publish a new version into Azure Artifacts.

![image](https://user-images.githubusercontent.com/99440004/184962042-fdab8687-0e0d-4aa3-bed3-6f74f192735d.png)

![image](https://user-images.githubusercontent.com/99440004/184962164-978ee874-dd8f-485c-a25e-89aee845ddd1.png)

Now let's create a deployment pipeline ie. Azure Release using our published artifact.

Add a new Azure Artifact.

![image](https://user-images.githubusercontent.com/99440004/184963188-acc753f0-4ca9-4cc3-9c04-0c203ba2727c.png)

Let's save and run our same old pipeline.

![image](https://user-images.githubusercontent.com/99440004/184965007-00db55eb-c761-492d-a808-f5bde8c85061.png)

![image](https://user-images.githubusercontent.com/99440004/184963471-2f2fcf7b-9ccb-4070-bf9c-75bb2b831dfc.png)

Now let's inspect the output logs.

![image](https://user-images.githubusercontent.com/99440004/184977988-794a3195-6041-4320-b2eb-229b642876f0.png)

![image](https://user-images.githubusercontent.com/99440004/184978043-c9f54b8f-7dd6-4dc4-ae9b-10951607ae05.png)

![image](https://user-images.githubusercontent.com/99440004/184978074-73178fc3-e8db-4f8f-bf6f-dd8651a82613.png)

