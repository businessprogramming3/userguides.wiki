What is AWS?



Amazon Web Services (AWS) is a server hosting service where users can create and run servers for Cloud based computing.

Step 1

To start, you need to create an account at aws.amazon.com. It is free to create an account, but you will need to enter in your billing address and a credit card to continue if you do not have time to wait for the credit but if you do then you can sign up as a student without a credit card.

Step 2- EC2

After logging in, use the Services drop down menu in the top left hand corner of the screen to view all of the services that AWS has to offer. We will be using the Elastic Compute Cloud (EC2) to create the new server. EC2 can either be found in the the "All AWS Services" tab or "Compute" tab in the Services drop down menu.

Step 3- Creating an Instance

On the EC2 dashboard, click the blue "Launch Instance" button that is located in the middle of the screen. Now we must select an Amazon Machine Image (AMI),which contains the software configuration needed to launch your instance.

Step 4- Selecting an AMI

On the left side of the screen, Select "Community AMIs" and use the search bar to find the newest version of Ubuntu.

Step 5- Instance Type

After selecting the Ubuntu AMI, you need to select the instance type. We'll be using the t2.mirco server since it's included with the free account. Unless you are running a GUI Server then you must allocate more memory somewhere around 10 gbs to get started.

Step 6- Configuring the Instance

On the Configure Instance Details page, shown following, set these values and leave the other values as their defaults:

Network: Choose an existing VPC, for example: vpc-f1b76594 (10.0.0.0/16) | tutorial-vpc Subnet: Choose an existing public subnet, for example: subnet-fe2adba7(10.0.0.0/24)| Tutorial-public | us-west-2a Auto-assign Public IP: Enable Step 7- Storage

Choose Next: Add Storage.

Step 8- Tagging Your Server On the Tag Instance page, shown following, set Value for the Name tag to tutorial-web-server, and then choose Next: Configure Security Group.

Configure Security Group- On the Configure Security Group page, shown following, choose Select an existing security group, and then choose an existing security group, for example: tutorial-securitygroup. The security group must include inbound rules for SSH and HTTP access.

Review and Launch.

On the Review Instance Launch page, shown following, verify your settings and then choose Launch.

On the Select an existing key pair or create a new key pair page, shown following, choose Create a new key pair and set Key pair name to tutorial-key-pair. Choose Download Key Pair, and then save the key pair file on your local machine. You use this key pair file to connect to your EC2 instance.

To launch your EC2 instance, choose Launch Instances. On the Launch Status page, shown following, note the identifier for your new EC2 instance, for example: i-7abfcfb8.

Once the Instance is booted copy the IP Address and login using Tel Net , go to the ssh settings and click auth browse for the key that you created above and save the session.
Step 9- Creating a Security Group

A security group is a set of firewall rules for your server.You can either create a new security group for your server or you can choose an existing one.

For creating a new security group, you need to have a HTTP type rule that is set to port 80 and the source is set to anywhere. Also, you must have a an SSH type rule that is set to port 22 and the source must be set to your IP address so you can access your server through PuTTY.

Here is a photo of a basic security setup that we used for a t2.medium server we set up in class.

Example Security Group

Step 10- Review and Launch

Review all of the settings for your server, and click "Launch" when you are ready to move on. You will next encounter a prompt to select or create a new key pair for your server.

New Key Prompt

Step 11- Creating a New Key Pair

Give your new key pair a name, and download the key pair file. Make sure to put this file somewhere safe, and easily obtainable for you. We have to be able to run our server through PuTTY so we must turn our key file into a file format that PuTTY will accept. Download and install PuTTY Gen for which ever operating system you are using so we can make that file transformation.

In PuTTY Gen, click "Load" to load an existing key file. Search for and select the key file you just downloaded.

PuTTY Gen

Make sure you change the type of files to search for to any type of file or you will not be able to locate the key file you downloaded from the AWS Website.

File Search

Add a passphrase to your key, and save both the private key and public key somewhere that you will remember.

PuTTY Gen Completed Key

Step 12- Accessing Your Server

After creating your key, launch your server. In the "Instances" tab, copy the Public IP address for your instance to your clipboard.

Instance Tab

Launch PuTTY and paste the IP address into the the "Host Name" bar.

PuTTY

Next, We have to add our newly made private key in order to access our server. Under the "SSH" tab on the left hand side, double-click on "Auth". In this section, we can browse for and select our new private key.

SSH Authentication

After selecting your key, double-click on the session tab to go back to the basic options for PuTTY. Make sure to save the session settings before connecting to the server, so you can just load the session again when you come back. Click "Open" to connect to your server. You will then be prompted to login as a user. Type in ubuntu and press enter. You will now be asked to put in your passphrase for your private key.

Ubuntu user and key passphrase

Now you are connected 
