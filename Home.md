# Deploy a sample Photosite Rails Application to AWS via Docker

In this project, we will create a Ruby on Rails application that implements only a part of a Photo Sharing site specifically only the comments section with data that already entered into a SQL-Lite database.

* [Youtube Walkthrough](https://github.com/SeshuVarma/websys/wiki#1-youtube-walkthrough)
* [Develop the Photosite app with the image files stored in AWS S3 services.](https://github.com/SeshuVarma/websys/wiki#2-develop-the-photosite-app-with-the-image-files-stored-in-aws-s3-services)
* [Dockerize a Photosite rails application](https://github.com/SeshuVarma/websys/wiki/Dockerize-a-Photosite-rails-application)
* [Demonstration of Launching Ec2 instance.](https://github.com/SeshuVarma/websys/wiki/Demonstration-of-Launching-Ec2-instance.)
* [Demonstration of Application working successfully deployed](https://github.com/SeshuVarma/websys/wiki/Demonstration-of-Application-working-successfully-deployed-via-Docker-on-Ec2)
* [Discussion of anything NOT working](https://github.com/SeshuVarma/websys/wiki/Discussion-of-anything-NOT-working)
* [Special ISSUE 1 - what happens when an instance stops running??](https://github.com/SeshuVarma/websys/wiki/Special-Issues-solutions)


# 1. Youtube Walkthrough

# 2. Develop the Photosite app with the image files stored in AWS S3 services.
    * All the necessary data related to the photosite application should be stored under the SQL-Lite database. Configure the rails application and make 
      sure it is connected to the database successfully. The core logic needs to be implemented.
    * Host Images on Amazon S3 and access the image using a generated public link in code.
    * Steps to host the images on S3 are listed below:
### i. Create S3 Bucket
Click Create Bucket, enter the name of the bucket, and choose Region: US Standard

![Image not displayed](https://websystems3.s3.amazonaws.com/Screenshot+(66).png)

### ii. Upload files to the S3 Bucket
Once created, click on the bucket name in the list on the left and then click Upload on the next screen

![](https://websystems3.s3.amazonaws.com/Screenshot+(76).png)

### iii. Get the public link of an object(image) from an S3 bucket in the following way:
In the Name list, select the checkbox next to the object you want to get the public link, and then copy the link on the object description page that appears.

![](https://websystems3.s3.amazonaws.com/Screenshot+(78).png)

Once everything is in place run the application and verify it by hitting the URL http://localhost:3000/. It should display an inventory of all users within the database. The user names must be links and by clicking on a user name should display the photos for that user.

![](https://websystems3.s3.amazonaws.com/Screenshot+(81).png)