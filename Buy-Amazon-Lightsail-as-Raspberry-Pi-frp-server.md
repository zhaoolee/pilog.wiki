Login in you Amazon Account

##  Amazon Lightsail

open [https://lightsail.aws.amazon.com/ls/webapp/home/instances](https://lightsail.aws.amazon.com/ls/webapp/home/instances)  and click **create instance**

<img width="1303" alt="image" src="https://user-images.githubusercontent.com/15868458/230761154-7a63bdd8-69c8-481d-a6d7-befe54ba1aa4.png">

## Create Instance

![creat-instance](https://user-images.githubusercontent.com/15868458/230762189-30cbe12e-20fa-44d9-96ea-0537fdfc255a.png)


##  Login to instance in Web


<img width="623" alt="image" src="https://user-images.githubusercontent.com/15868458/230763055-a4a3611c-963e-41b4-947c-839c37a284ca.png">


## Login to instance by terminal(macOS) or powershell(Windows)



- download ssh key

<img width="704" alt="image" src="https://user-images.githubusercontent.com/15868458/230763135-f18b1613-8a8e-4219-8fd0-654d260eee8c.png">

<img width="997" alt="image" src="https://user-images.githubusercontent.com/15868458/230763215-d4d733e7-82a9-4ead-9a33-86aa97d89ad3.png">






- login


![image](https://user-images.githubusercontent.com/15868458/230763594-9b4ba303-dbb4-4cee-8940-c9cd666dfef1.png)



```
chmod 440 ./LightsailDefaultKey-us-east-1.pem
ssh -i LightsailDefaultKey-us-east-1.pem ubuntu@54.******.82
```

![image](https://user-images.githubusercontent.com/15868458/230763467-e8c8a5b9-f744-4130-92e5-8d666b64724b.png)

## set the password for user who name 「ubuntu」



```
sudo passwd ubuntu
```

![image](https://user-images.githubusercontent.com/15868458/230769719-a05d2644-ee84-4531-950e-4df6d660dc1d.png)

