# Azure Libraries

Create a new Azure Variables from Libraries

![image](https://user-images.githubusercontent.com/99440004/183834923-6240a6ee-66d3-4ee0-af3e-af7994a12ad5.png)

Create some Key: Value pairs in your variable group. We can also mask or hide the values and save the variable group.

![image](https://user-images.githubusercontent.com/99440004/183836083-6671e7a4-8a96-4628-b67a-6ee5e913fd08.png)

We can also restrict or grant pipeline permissions.

![image](https://user-images.githubusercontent.com/99440004/183836972-0295d7e6-084d-421b-bf64-e0e300585ab0.png)

For now we can only use Variable Groups in our YAML Pipelines.

By providing our variable groups in the name Variable section we can access all the variable values that we have provided in our Variable Group.

![image](https://user-images.githubusercontent.com/99440004/183840358-e980334d-32ad-4c37-aa2c-39b3a73c15ca.png)

And by using $(variable name) we can access fetch their values.

![image](https://user-images.githubusercontent.com/99440004/183840647-edef8292-b22b-42f1-9d6c-0017ad73a115.png)

![image](https://user-images.githubusercontent.com/99440004/183840701-0adb3b1d-709f-4a8c-a116-097ca3d8f953.png)

Though we cannot echo the protected variables.

![image](https://user-images.githubusercontent.com/99440004/183840828-014c7866-2353-454a-8c52-2e2cfdf53cf7.png)

Similarly goes for Secure Files in Azure Library.

First upload a new Secure file.

![image](https://user-images.githubusercontent.com/99440004/183841059-dd4cb7e5-4d9e-45ce-b5bc-36d178c6ca72.png)

![image](https://user-images.githubusercontent.com/99440004/183841237-f8474b96-1542-4e15-b50b-4beba81f82a6.png)

Similarly we can also pass secure files in our YAML pipelines.

`- task: DownloadSecureFile@1`
  `name: caCertificate`
  `displayName: 'Download CA certificate'`
  `inputs:`
    `secureFile: 'myCACertificate.pem'`

`- script: |`
    `echo Installing $(caCertificate.secureFilePath) to the trusted CA directory...`
    `sudo chown root:root $(caCertificate.secureFilePath)`
    `sudo chmod a+r $(caCertificate.secureFilePath)`
    `sudo ln -s -t /etc/ssl/certs/ $(caCertificate.secureFilePath)`