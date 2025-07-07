The following is a short guide to the admin interface, the main goal is to show how to get the app up and running after its installed and run on a server.

First login to the admin interface via the `/admin` path.

![image](https://github.com/user-attachments/assets/035834d4-1962-4988-b046-5164a5fab472)

The credentials will be hardcoded in the app, so get them from there.

# Generate and upload users
From here we need to create some accounts for our users

![image](https://github.com/user-attachments/assets/837a91dc-5c26-4a99-b4df-c3d95dbe6663)

**NOTE: If you do not enter a number of users to generate the application will throw an error**

Once the users has been generated the file can be uploaded to the application.

![image](https://github.com/user-attachments/assets/20ed3a6a-9d03-4e7d-89b9-3ef68716eec6)

Once this is completed the users will be shown in the admin interface.

![image](https://github.com/user-attachments/assets/0f66d2ba-e8bd-4a3b-952b-2aa2d98975a4)

# Upload routes
Next we need to upload the routes of the competition.
Please note that the routes .csv file will need to have the following format:

`nr;area;name;grade;slings`

`4;tester;Difficault;4a;5`

`5;Overen;Borte med blæsten;4b;6`

Once uploaded they will also appear in the interface:

![image](https://github.com/user-attachments/assets/5f5defe4-c7b5-4839-98c9-550788bea3de)

Now everything is ready for the users to start the competition.

# Downloading files and results
For downloading the results the following buttons in the interface can be used:

![image](https://github.com/user-attachments/assets/730f8810-85fd-4ff1-96f2-7b459f625503)

# Check Competition enteries
If you want to check the state of the competition and the entries in the database this is also shown in the interface:

![image](https://github.com/user-attachments/assets/51ed08f5-2239-42bc-ae05-feabb1052d4d)

# Logs
The logs is shown in the bottom of the interface, these are useful for keeping track of traffic and checking for errors:

![image](https://github.com/user-attachments/assets/12f9d124-4057-412b-b990-6453447a6a56)

# Deleting/resetting the database
Lastly if you need to reset the database the button on the bottom of the page will delete the database, if done please take a backup. This will delete everything. Please be careful!

![image](https://github.com/user-attachments/assets/395fdbac-6795-437c-b0cc-1ff24dfd144a)
