STEP-1:- We need to create or login into an aws account because to access the aws resources

Step-2: After signing up we need to create an EC2 instances as below
![Screenshot (5)](https://user-images.githubusercontent.com/100748085/156822704-acfeb346-d62d-4d74-a215-c57340f1f801.png)


Step-3: after following all steps we need to give access to Anywhere rather custom
![156171600-d58707a8-5299-4bfc-ad9a-d17e170bebd7](https://user-images.githubusercontent.com/100748085/156822771-ce6f9466-9da9-4298-b84d-f7d33d4b46ad.png)


Step-4:after creating an instance it will ask to generate a key-pair value to access the perticular instance 

Step-5: NO we need to load that key into puttygen tool because PuTTYgen is an key generator tool for creating SSH keys for PuTTY.

![156172032-6153ebec-7016-450c-b79c-7e50ea13af00](https://user-images.githubusercontent.com/100748085/156822159-6c305879-cf5c-4451-af4c-0995d822019c.png)







Step-6: AFter loading that key we need to save as .ppk file which is a putty private key extension Step-7: We need to connect the rails application to aws by updating hostname in putty which was an public ip generated in Ec2 instance.
![156172467-dbb1e1fe-7a12-48c3-b860-623361517dcb](https://user-images.githubusercontent.com/100748085/156822096-0c350018-e7f0-43d6-ae26-3aadb0f3c32a.png)



STep-8 we need to pull image from docker-hub into ec2 instance using command sudo docker run -it -p 3000:3000 xxxxxx /photosite:photositeapp



Step-9 Navigate to 127.0.0.1:3000 to DISPLAY PAGE

![Screenshot (7)](https://user-images.githubusercontent.com/100748085/156822500-707e9941-b49f-4934-8ef9-870a7ae47200.png)


STEP-10: click on user to display each individual profile

![Screenshot (8)](https://user-images.githubusercontent.com/100748085/156822628-dcaff67a-9683-462c-9ba1-9d0df0dac4f8.png)


PROFILE-1

![Screenshot (9)](https://user-images.githubusercontent.com/100748085/156822549-43c981b0-cfcb-4c1c-8bd1-9cb5c90269c2.png)


PROFILE-2



Here we need to create a s3 BUCKET AND CODE TO IMPLEMENT IMAGES FROM BUCKET







![Screenshot (6)](https://user-images.githubusercontent.com/100748085/156821169-060601a4-7d28-461c-b1b1-72c2619f9194.png)




