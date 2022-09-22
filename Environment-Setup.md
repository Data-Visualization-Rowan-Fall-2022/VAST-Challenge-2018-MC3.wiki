# SQL
## Install SQL Client
Download pgAdmin: https://www.pgadmin.org/download/
Select your operating system and then download and install the application
## Connect to DB
1. Open up pgAdmin
2. If it is your first time it will ask you to create a master password.  You can set it to whatever you want, this is specific to you.  You will have to enter this every time you open pgAdmin
3.If it's your first login it might prompt you to add a server, if not you can right click on "Servers" and then mouse over "Register" and then click "Server"
![pgAdmin_RegisterServer1](https://user-images.githubusercontent.com/91506914/191725658-dc9bc298-a2af-47dc-984a-a7e2bdd6d8ed.png)
4. In the dialog that pops up, give it a "Name".  This is specific to you you can call it whatever you want.  
![pgAdmin_RegisterServer2](https://user-images.githubusercontent.com/91506914/191725748-a1694da1-3410-4857-9d4b-80a7961d0582.png)
5. Click on "Connection" and then enter the DB IP in "Host name/address".  Change username from "postgres" to your username and enter in your password for 
![pgAdmin_RegisterServer3](https://user-images.githubusercontent.com/91506914/191725766-c4d2be15-163d-4ed8-b92e-dcb9fdbc522f.png)
password.  the IP, username and password will be sent to you independently.
6.  Hit "Save" and then it should connect!  If you get an error check that the IP is correct, and so is your username and password.  If they are all accurate, reach out to @stantonp7 to reconfigure your credentials.
7. After connecting if you expand the server you should see 3 databases.  the one we will be using is called "main".
![pgAdmin_RegisterServer4](https://user-images.githubusercontent.com/91506914/191725787-2af190c1-30fb-4e2a-be0f-e2dbe58fc5af.png)



