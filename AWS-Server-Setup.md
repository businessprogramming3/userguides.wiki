What is AWS?

![](https://www.google.com/imgres?imgurl=https%3A%2F%2Fupload.wikimedia.org%2Fwikipedia%2Fcommons%2Fthumb%2F1%2F1d%2FAmazonWebservices_Logo.svg%2F2000px-AmazonWebservices_Logo.svg.png&imgrefurl=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FAmazon_Web_Services&docid=JSgXJbxN-7t0-M&tbnid=dYaWE8XWi26sLM%3A&vet=1&w=2000&h=752&bih=662&biw=1366&ved=0ahUKEwjkutm_2NjQAhVBxYMKHYmsBDAQMwg8KAAwAA&iact=mrc&uact=8) 

Amazon Web Services (AWS) is a server hosting service where users can create and run servers for Cloud based computing.

Step 1

To start, you need to create an account at aws.amazon.com. It is free to create an account, but you will need to enter in your billing address and a credit card to continue if you do not have time to wait for the credit but if you do then you can sign up as a student without a credit card.

Step 2- EC2

After logging in, use the Services drop down menu in the top left hand corner of the screen to view all of the services that AWS has to offer. We will be using the Elastic Compute Cloud (EC2) to create the new server. EC2 can either be found in the the "All AWS Services" tab or "Compute" tab in the Services drop down menu.

Step 3- Creating an Instance

On the EC2 dashboard, click the blue "Launch Instance" button that is located in the middle of the screen. Now we must select an Amazon Machine Image (AMI),which contains the software configuration needed to launch your instance.

![](https://www.google.com/imgres?imgurl=http%3A%2F%2Fstatic.iphonelife.com%2Fsites%2Fiphonelife.com%2Ffiles%2Fu31369%2FFig004AWSConsole.jpg&imgrefurl=http%3A%2F%2Fwww.iphonelife.com%2Fblog%2F31369%2Funleash-your-inner-app-developer-part-37-amazon-web-services-your-ios-apps&docid=bjLuimwhAMPtWM&tbnid=d0zx3jBb-IVPTM%3A&vet=1&w=654&h=540&bih=662&biw=1366&ved=0ahUKEwjkutm_2NjQAhVBxYMKHYmsBDAQMwiGASg_MD8&iact=mrc&uact=8)

Step 4- Selecting an AMI

On the left side of the screen, Select "Community AMIs" and use the search bar to find the newest version of Ubuntu.

Step 5- Instance Type

After selecting the Ubuntu AMI, you need to select the instance type. We'll be using the t2.mirco server since it's included with the free account. Unless you are running a GUI Server then you must allocate more memory somewhere around 10 gbs to get started.

Step 6- Configuring the Instance

On the Configure Instance Details page, shown following, set these values and leave the other values as their defaults:

Network: Choose an existing VPC, for example: vpc-f1b76594 (10.0.0.0/16) | tutorial-vpc
Subnet: Choose an existing public subnet, for example: subnet-fe2adba7(10.0.0.0/24)| Tutorial-public | us-west-2a
Auto-assign Public IP: Enable
Step 7- Storage

Choose Next: Add Storage.

Step 8- Tagging Your Server
On the Tag Instance page, shown following, set Value for the Name tag to tutorial-web-server, and then choose Next: Configure Security Group.

https://www.google.com/imgres?imgurl=http%3A%2F%2Fcommunity.mis.temple.edu%2Fmis4595sec002fall2015%2Ffiles%2F2015%2F10%2FAWS.png&imgrefurl=http%3A%2F%2Fcommunity.mis.temple.edu%2Fmis4595sec002fall2015%2F2015%2F10%2F06%2Famazon-web-services-aws-and-cloud-applications%2F&docid=CpFw6FWpsOueOM&tbnid=nMmSM-mSgTpnUM%3A&vet=1&w=976&h=503&bih=662&biw=1366&ved=0ahUKEwjkutm_2NjQAhVBxYMKHYmsBDAQMwiTAShMMEw&iact=mrc&uact=8

9. Configure Security Group-
On the Configure Security Group page, shown following, choose Select an existing security group, and then choose an existing security group, for example: tutorial-securitygroup. The security group must include inbound rules for SSH and HTTP access.

10. Review and Launch.

11. On the Review Instance Launch page, shown following, verify your settings and then choose Launch.

12. On the Select an existing key pair or create a new key pair page, shown following, choose Create a new key pair and set Key pair name to tutorial-key-pair. Choose Download Key Pair, and then save the key pair file on your local machine. You use this key pair file to connect to your EC2 instance.


***
13. To launch your EC2 instance, choose Launch Instances. On the Launch Status page, shown following, note the identifier for your new EC2 instance, for example: i-7abfcfb8.

14. Once the Instance is booted copy the IP Address and login using Tel Net , go to the ssh settings and click auth browse for the key that you created above and save the session. 
# # 