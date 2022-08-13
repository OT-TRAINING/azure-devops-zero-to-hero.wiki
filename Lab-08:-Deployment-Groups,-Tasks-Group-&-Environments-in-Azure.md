# Deployment Groups, Tasks Group & Environments in Azure

A deployment group is a logical set of deployment target machines that have agents installed on each one. Deployment groups represent the physical environments; for example, "Dev", "Test", or "Production" environment. In effect, a deployment group is just another grouping of agents, much like an agent pool.

First we will add a Deployment Group

![image](https://user-images.githubusercontent.com/99440004/183871660-5ba9d5d5-691f-4ba4-9d07-ae6b6fc52e6e.png)

![image](https://user-images.githubusercontent.com/99440004/183871861-60ff864a-45bf-42a0-9ca5-61067af01329.png)

Now on the basis of OS whether Windows or Linux we will copy the commands and run it in our machines to configure them in our Deployment Groups.

![image](https://user-images.githubusercontent.com/99440004/183872662-2c2b2ad2-07d5-4889-a031-7d09000c7300.png)

After successful completion of the script our machines will be up and running.

![image](https://user-images.githubusercontent.com/99440004/183873049-6283fcc8-40e5-4361-a241-0ebd05af5dff.png)

Now we can add a Deployment Group Job