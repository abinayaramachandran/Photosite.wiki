**Photosite **
This project store data of users like their photos and comments in sqlite database and use ruby on rails to build a aproject which is used to retrive data from database and show in webpage. It will display the list of users. If we clik on any user, it will display all the photos related to the users and comments made to that photo.

**Youtube URL** :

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
 2) what happens when you reboot an instance and what can you do?



