**Note: You should install ModSecurity on the server that's hosting Apache as you will need Apache for this**
1. Update the repository by running the command ```sudo dnf update -y``` 

![app server modsecurity sudo dnf update repo](https://user-images.githubusercontent.com/47866785/166082576-3bbdbad5-c6b6-4dea-b137-86ddbd7263d5.jpg)


2. Run the command ```sudo dnf install mod_security``` to download and install the ModSecurity Apache module. Press ```y```

![app server modsecurity sudo dnf install modsecurity](https://user-images.githubusercontent.com/47866785/166082305-4c8515f1-8a3b-433d-a0d1-1272828e7c22.jpg)

![app server modsecurity sudo yum install modsecurity yes](https://user-images.githubusercontent.com/47866785/166081068-e78a1911-bf4c-437e-a1ff-6e463e8bc388.jpg)

![app server modsecurity sudo yum install modsecurity complete output](https://user-images.githubusercontent.com/47866785/166081195-f750d694-fc9f-48e4-ada8-278c3682e55d.jpg)

3. Run the command ```sudo systemctl restart httpd``` to restart Apache

![app server modsecurity sudo restart apache](https://user-images.githubusercontent.com/47866785/166081323-90c6c4cd-1cfa-4d77-90e2-49b7fb30169d.jpg)

4. Make sure the version of modsecurity you installed is at least 2.9 with the command ```sudo dnf info mod_security```

![app server modsecurity sudo dnf info modsecurity](https://user-images.githubusercontent.com/47866785/166082463-82ab255b-6295-4571-995f-bfde2297f0df.jpg)

5.
