# Deployment Groups & Environments in Azure

## Deployment Groups

A deployment group is a logical set of deployment target machines that have agents installed on each one. Deployment groups represent the physical environments; for example, "Dev", "Test", or "Production" environment. In effect, a deployment group is just another grouping of agents, much like an agent pool.

First we will add a Deployment Group

![image](https://user-images.githubusercontent.com/99440004/183871660-5ba9d5d5-691f-4ba4-9d07-ae6b6fc52e6e.png)

![image](https://user-images.githubusercontent.com/99440004/183871861-60ff864a-45bf-42a0-9ca5-61067af01329.png)

Now on the basis of OS whether Windows or Linux we will copy the commands and run it in our machines to configure them in our Deployment Groups.

![image](https://user-images.githubusercontent.com/99440004/183872662-2c2b2ad2-07d5-4889-a031-7d09000c7300.png)

After successful completion of the script our machines will be up and running.

![image](https://user-images.githubusercontent.com/99440004/183873049-6283fcc8-40e5-4361-a241-0ebd05af5dff.png)

Now we can add a Deployment Group Job in our release pipeline.

![image](https://user-images.githubusercontent.com/99440004/184554867-031037c4-bf2d-4bf9-b3d0-67508d5aca8e.png)

And add few similar steps that we earlier added in our release pipeline.

Let's again host a site using Nginx webserver.

![image](https://user-images.githubusercontent.com/99440004/184555023-27041715-84ef-4bb5-aeb4-74551ec0517b.png)

![image](https://user-images.githubusercontent.com/99440004/184555028-12ab89b5-6f91-45ab-8d6d-8e59471b4894.png)

![image](https://user-images.githubusercontent.com/99440004/184555161-964f41cd-643f-48f2-b69d-8d5397217251.png)

![image](https://user-images.githubusercontent.com/99440004/184555180-b3209534-712a-4c14-8530-1123d3419321.png)

![image](https://user-images.githubusercontent.com/99440004/184555189-92fb19d0-6c60-4270-af32-08b091bbc02f.png)

![image](https://user-images.githubusercontent.com/99440004/184555196-21dd722c-3dd3-4136-9556-5ed4a02812c2.png)

Now let's save the changes and Create Release.

As we have already configured 2 Deployment Agents in our Deployment Group, so it'll present different logs for different deployment group.

![image](https://user-images.githubusercontent.com/99440004/184555242-5939b4e0-696e-4b5a-86ef-9aa4052f2ef4.png)

Let's inspect each stage of our pipeline and examine whether they performed as expected or not.

![image](https://user-images.githubusercontent.com/99440004/184555258-48cf9cf0-3a6b-4089-bd15-09b852ecb013.png)

Initialize Job.

![image](https://user-images.githubusercontent.com/99440004/184555301-984350e6-de12-4f47-be6b-621ba7ea1791.png)

Download Artifacts.

![image](https://user-images.githubusercontent.com/99440004/184555320-688d1e7c-52b1-4d69-87ea-94d122611892.png)

Install Nginx

![image](https://user-images.githubusercontent.com/99440004/184555400-2edb8f8e-9e51-4554-a4a8-8615a6b25455.png)

Rename file.txt

![image](https://user-images.githubusercontent.com/99440004/184555408-9adc1d2c-208c-4e83-b62e-31adc705be00.png)

Rename index.html

![image](https://user-images.githubusercontent.com/99440004/184555415-2628b6fc-ce9f-4028-896b-2e6b7a30b464.png)

Copy index.html

![image](https://user-images.githubusercontent.com/99440004/184555428-21ca1bb4-bdca-41b9-8a15-cb0e0b7c1430.png)

Restart Nginx

![image](https://user-images.githubusercontent.com/99440004/184555441-a2960040-03b4-409c-a4c8-5deb9aa5d999.png)

Curl Localhost

![image](https://user-images.githubusercontent.com/99440004/184555454-329806bc-7e52-470a-9a67-131875fad90d.png)

And the similar logs were generated for our second deployment agent in our deployment group.

![image](https://user-images.githubusercontent.com/99440004/184555485-6e2809b2-4fe5-4d8e-a5e6-0922374283e3.png)

![image](https://user-images.githubusercontent.com/99440004/184552155-215591bf-eca1-4dd1-b4ac-1242990a9f2a.png)

Now let's inspect the status of our deployment group.

![image](https://user-images.githubusercontent.com/99440004/184555559-08626502-0edd-4971-8deb-6e5a4411afbd.png)

As we can see that both our targets Release-18 of the build Stage-1.

And that's how we can manage multiple deployments using single pipeline.

## Environments Group

Let's create an environment in Azure Devops.

![image](https://user-images.githubusercontent.com/99440004/184557515-1b0fba82-b126-49ac-abe7-0c8d5011e2fe.png)

Add an VM resource.

![image](https://user-images.githubusercontent.com/99440004/184557528-8d5cf57f-2896-401e-9382-e8933d7504fe.png)

Now simply copy the given command and paste it into our Linux server.

![image](https://user-images.githubusercontent.com/99440004/184557565-35a1690a-7eb7-4160-bdf9-766b7ea0b7dd.png)

![image](https://user-images.githubusercontent.com/99440004/184557631-de4cc6d3-023a-499e-a567-c02f20874184.png)

![image](https://user-images.githubusercontent.com/99440004/184557666-4acf71ec-0c36-4b23-a867-1dc102fecc20.png)

Similarly we can add multiple servers into our environment.

![image](https://user-images.githubusercontent.com/99440004/184557842-9fc10096-86d2-45e3-9185-c49bd76757d3.png)

Now we can use the environment in our pipelines.

![image](https://user-images.githubusercontent.com/99440004/184718036-9d6e1f41-232d-45b1-ba23-4912c3c1755b.png)

![image](https://user-images.githubusercontent.com/99440004/184718131-0a5246ae-c30f-4c2d-9f0c-40aa84ec824e.png)

And that's how we can deploy into our Environment

![image](https://user-images.githubusercontent.com/99440004/184718344-29621d83-5aae-422a-b05b-09ad602c94c4.png)

![image](https://user-images.githubusercontent.com/99440004/184718251-2ecca120-12a9-4e5d-ba33-46ef144fef1b.png)
