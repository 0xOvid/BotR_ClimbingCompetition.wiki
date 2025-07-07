This page contains a quick demo of the flow from setting up the application on a cloud server (digital ocean), setting the DNS name (namecheap), and checking that it worked.

# Setup Cloud server (Digital ocean)
## Create Droplet
The first step of the process is to create a server in the cloud. For this I will use digital ocean, here a server is called a droplet.
See this guide if you are having any issues: https://docs.digitalocean.com/products/droplets/how-to/create/

![image](https://github.com/user-attachments/assets/80ccdb96-4be0-48c5-9cb0-6493850a7156)

Select the appropriate datacenter location
![image](https://github.com/user-attachments/assets/a378ca9f-b048-4247-8be4-37eaaf978881)

Choose the operating system, here its important to pick ubuntu since I have not tested the app on anything other and therefore cannot garuentie that it works on other distros.
![image](https://github.com/user-attachments/assets/5db31e33-a3f5-4ab1-84e4-91d60e322735)

Next is the scale and size of the droplet, here keep in mind the amount of users that will use the application, the budget, and the time frame of use. For demonstration purposes I have just chosen the cheapest option.
![image](https://github.com/user-attachments/assets/aea47d96-5686-4355-8d6d-ff9a8393f119)

Next is the backup and password, please use a strong password and write it down so that you do not use access. Backups might be relevant if the server is running over multiple days. Still here I would recommend just exporting the database since this is the key component.
![image](https://github.com/user-attachments/assets/74457064-4bd2-485a-b947-c933c16a9c62)

Now the last thing to do is to press create and wait for the droplet to be up and running.
![image](https://github.com/user-attachments/assets/a34c74ad-582e-4a7e-b13c-f97ad9211134)

## Accessing the Droplet
Now we go back to the droplet page
![image](https://github.com/user-attachments/assets/c48c60b9-9ec6-45bc-b586-adfc3a116435)
When the green dot appears the droplet is ready for use.

To access the droplet first click the droplet name, in this case "ubuntu-s-1vcpu-512mb-10gb-fra1-01". This will bring you to the following page:
![image](https://github.com/user-attachments/assets/9ced9de7-30ae-4885-a61d-492e0536fe7a)
In this screenshot the following useful information nd navigation is presented:
1. The external IP address of the droplet, this is how we will access the application running on the droplet until we get a domain name setup for it
2. The access - this is where we can get access to the droplet
3. Destroy - this is where we will decommision the droplet when we are done

Clicking "Access" and then "Launch Droplet console" will create a pop out window allowing us to get console access to the droplet server.
![image](https://github.com/user-attachments/assets/15c39f07-7dd0-4153-9777-505514546573)



## Installing and running the application
Now we can get started on installing and running the application itself, to this you can simply run the following command (ctrl+shift+v to paste into the console):
`wget -O - https://raw.githubusercontent.com/0xOvid/BotR_ClimbingCompetition/refs/heads/main/make.sh | sh`
This command will get the project from github, install required dependencies , run tests on the app, and start the whole thing using "screen".
The console will look like this when done:
![image](https://github.com/user-attachments/assets/705e90ed-84dc-4ec6-9125-d2d19095b38c)


Now we can access the application to check that everything worked as expected, for this we will use the external IP noted earlier, in this case "64.225.106.165". Since our application is running using HTTP on port 80 we can access it in a browser with the following URL: http://64.225.106.165 (this will change on other deployments)

And success the application is now running in the cloud:
![image](https://github.com/user-attachments/assets/30fe632d-f1cc-4e35-b0c6-37dc7e9d59d8)

# Setting up Domain name (namecheap)
If you are having any issues please refer to the following guides:
- https://www.namecheap.com/support/knowledgebase/article.aspx/10375/2208/how-do-i-link-a-domain-to-my-digitalocean-account/
- https://docs.digitalocean.com/products/networking/dns/getting-started/dns-registrars/

## Point Namecheap to your DigitalOcean
For this I assume that you have already bought a domain, here you see some of mine
![image](https://github.com/user-attachments/assets/229b3ef0-0b65-4f42-8b3d-39668553d149)

First select the "manage" button and from there set the following values as your custom DNS, this will point the domain to your Digital ocean account.
![image](https://github.com/user-attachments/assets/b254e798-0f57-4169-9928-e4708692f323)

From here go back to digital ocean, and go to the "networking" tab and the the "domain" tab, here you can enter your domain name.
![image](https://github.com/user-attachments/assets/4b471a5e-a493-49c9-b769-a63a6232b99f)

Once done click "Add domain". You will be brought to the following page
![image](https://github.com/user-attachments/assets/b3273acf-1cf9-4c41-b117-2ed2d0b0bb60)

## Point domain to droplet
Next we need to get our domain to resolve to our droplet.
For this we can simply create an "A" record and point it to our droplet, here I'm using a wildcard "*" meaning that all requests will go to the droplet. If you wanted something like a subdomain such as "botr.webpage.com" then you would enter "botr" instead of "*"
![image](https://github.com/user-attachments/assets/4cc46c9b-7457-490f-a673-895498c1eb48)

so now when we try to access "anything.shittymalware.xyz" we will get sent to our web page.
![image](https://github.com/user-attachments/assets/964f7e59-064e-47f6-ad3d-1012b0ed17b0)

