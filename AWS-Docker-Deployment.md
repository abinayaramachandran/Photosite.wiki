**Photosite **
This project store data of users like their photos and comments in sqlite database and use ruby on rails to build a aproject which is used to retrive data from database and show in webpage. It will display the list of users. If we clik on any user, it will display all the photos related to the users and comments made to that photo.

**Youtube URL** : [https://youtu.be/O1aDxcDozCo](https://youtu.be/O1aDxcDozCo)

**Docker**:
 To work with docker, we should 
install the docker locally. Then we should create a "dockerfile" in our project which contains all the command to build the project. Then we need to build the dockerfile using the docker build command
"docker build -t photosite Photosite". This will create a docker image which will be deployed in aws instance.
![](https://github.com/abinayaramachandran/Photosite/blob/master/docker1.png)
Run the docker image and check whether application is working properly.
![](https://github.com/abinayaramachandran/Photosite/blob/master/docker2.png)

**Deploy in aws cloud**
Create a instance of server in aws:
1) Choose an Amazon Machine Image where you want to deploy
![](https://github.com/abinayaramachandran/Photosite/blob/master/aws1.png)
2) Choose an Instance Type
![](https://github.com/abinayaramachandran/Photosite/blob/master/aws2.png)
3) Configure Instance Details
![](https://github.com/abinayaramachandran/Photosite/blob/master/aws3.png)
4) Add Storage size we need
![](https://github.com/abinayaramachandran/Photosite/blob/master/aws4.png)
5) Add key value pair
![](https://github.com/abinayaramachandran/Photosite/blob/master/aws5.png)
6) Select the security needed for the server
![](https://github.com/abinayaramachandran/Photosite/blob/master/aws6.png)

Download the .pem file while we use to connect to aws from local.
Once the instance instance is up and running, connect it with local using ssh.
Use this command to connect to aws from local
"ssh -i "Downloads/WebSystems.pem" ec2-user@ec2-52-91-191-77.compute-1.amazonaws.com"
![](https://github.com/abinayaramachandran/Photosite/blob/master/local-aws1.png)
Then, Do docker login
![](https://github.com/abinayaramachandran/Photosite/blob/master/local-aws2.png)

Pull the image from  docker hub
"docker pull abinayaramachandran/photosite_r2:1"
![](https://github.com/abinayaramachandran/Photosite/blob/master/local-aws3.png)

Run docker image using the command
"sudo docker run -p 3000:3000 abinayaramachandran/photosite_r2:1"
![](https://github.com/abinayaramachandran/Photosite/blob/master/local-aws4.png)
![](https://github.com/abinayaramachandran/Photosite/blob/master/local-aws5.png)

Now Photosite is up and running in aws cloud:
![](https://github.com/abinayaramachandran/Photosite/blob/master/app-aws1.png)
![](https://github.com/abinayaramachandran/Photosite/blob/master/app-aws2.png)


**Special Questions:**
 1) what happens when an instance stops running?
   The data are lost if the instance is created with an ephemeral storage when it stopped running. If the instance is created with Elastic Block Store(EBS), it can retain the data even if it stops running with its persistent storage. This also does a frequent backup of the state in case of an issue. Also, the public ipv4 address is changes when you restart the instance if it’s not associated with Elastic IP address

 2) what happens when you reboot an instance and what can you do?
   When you stop/start your instance, the IP address will change. If you reboot the instance, it will keep the same IP addresses. If you only need a fixed public IP address, you can assign an Elastic IP address to your instance. If you need both public and private IP addresses to remain the same throughout the lifetime of the instance, you can launch your instance in VPC instead. The private IP address assigned to an instance in VPC remains with the instance through to termination. 
  An instance reboot is equivalent to an operating system reboot. In most cases, it takes only a few minutes to reboot your instance. When you reboot an instance, it remains on the same physical host, so your instance keeps its public DNS name (IPv4), private IPv4 address, IPv6 address (if applicable), and any data on its instance store volumes.
To ensure efficient use of Elastic IP addresses, Amazon impose a small hourly charge if an Elastic IP address is not associated with a running instance.

3) DISCUSS EC2 (Amazon's IaaS option) for our RoR project versus using ElasticBeanstalk (Amazon's PaaS opton)
EC2
EC2 is Amazon's service that allows you to create a server (AWS calls these instances) in the AWS cloud. You pay by the hour and only what you use. You can do whatever you want with this instance as well as launch n number of instances.
Elastic Beanstalk
Elastic Beanstalk is one layer of abstraction away from the EC2 layer. Elastic Beanstalk will setup an "environment" for you that can contain several EC2 instances, an optional database, as well as a few other AWS components such as Elastic Load Balancer, Auto-Scaling Group, Security Group. Then Elastic Beanstalk will manage these items for you whenever you want to update your software running in AWS. Elastic Beanstalk doesn't add any cost on top of these resources that it creates for you. If you have 10 hours of EC2 usage, then all you pay is 10 compute hours.
How you could accomplish the tasks?
Help documents showed how to deploy an application onto EC2 instance using Ruby on Rails, PuTTy, WinFTP. But I researched on using only Rubymine IDE for the complete deployment process and deployed it successfully. Initially I faced issues in setting the security rules in establishing SSH and TCP connection and later fixed it. I referred stack overflow and many other websites when I faced weird errors.





