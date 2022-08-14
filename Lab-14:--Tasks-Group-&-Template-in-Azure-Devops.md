# Task Group

Let's assume of a scenario in which you are repeating few tasks from your pipeline again and again into multiple stages and/or pipelines or projects. In that case it gets really tiring to repeat and configure each task individually. Azure Devops provides the feature of Task Group in which we can encapsulate a sequence of tasks from our build or release pipelines and reuse those tasks into other pipelines.

It is recommended to ensure that all of the tasks you want to include in a task group have their parameters defined as variables, such as $(MyVariable), where you want to be able to configure these parameters when you use the task group. Variables used in the tasks are automatically extracted and converted into parameters for the task group. Values of these configuration variables will be converted into default values for the task group.

If you specify a value (instead of a variable) for a parameter, that value becomes a fixed parameter value and cannot be exposed as a parameter to the task group.

But to build the understanding of the concept we will create a Task Group that does not require parameters.

Let's go to one of our release pipeline and select few steps that we would like to create a group of.

![image](https://user-images.githubusercontent.com/99440004/184556993-ad124ccf-34e0-4629-9004-ca73cc1a24ff.png)

Now Right Click over the selected tasks and select create task group.

![image](https://user-images.githubusercontent.com/99440004/184557025-03a78fdf-2bc5-421a-97b3-88ac5ad6d585.png)

Save the Task Group.

![image](https://user-images.githubusercontent.com/99440004/184557069-aeb532b2-e855-4fa9-8230-6c9801989ddd.png)

![image](https://user-images.githubusercontent.com/99440004/184557079-c408a3ed-6523-409b-ac9b-aa1050b54046.png)

Now we can reuse the same task group in any of our release pipeline. 

Similarly we can perform same steps to save a task group from build pipeline.

Now let's reuse the same Task Group.

![image](https://user-images.githubusercontent.com/99440004/184557133-a4a7ce81-1c32-40f0-923d-dc2c990ae21d.png)

![image](https://user-images.githubusercontent.com/99440004/184557297-6d08e5f7-bcdf-45c8-b84a-bde55af84e30.png)

![image](https://user-images.githubusercontent.com/99440004/184557332-ccbe11f4-7be9-460e-bdde-d47e9b5c185c.png)

![image](https://user-images.githubusercontent.com/99440004/184557343-2af053a5-febb-4d05-8027-8cd7899ac36f.png)

And that's how we can reuse the repeating tasks into different pipelines.
We can also version our Task Groups.


# Template