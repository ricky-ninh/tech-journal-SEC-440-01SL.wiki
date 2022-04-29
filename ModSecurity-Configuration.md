**Note: You should install ModSecurity on the server that's hosting Apache as you will need Apache for this**
1. Update the repository by running the command ```sudo yum update -y``` 

![app server modsecurity sudo yum update repo](https://user-images.githubusercontent.com/47866785/166080712-bad6f6e0-f307-4210-81ad-7ae532ceee9c.jpg)


2. Run the command ```sudo yum install mod_security``` to download and install the ModSecurity Apache module. Press ```y```

![app server modsecurity sudo yum install modsecurity](https://user-images.githubusercontent.com/47866785/166080972-55622faa-061a-4dce-9364-282e25a91f20.jpg)

![app server modsecurity sudo yum install modsecurity yes](https://user-images.githubusercontent.com/47866785/166081068-e78a1911-bf4c-437e-a1ff-6e463e8bc388.jpg)

![app server modsecurity sudo yum install modsecurity complete output](https://user-images.githubusercontent.com/47866785/166081195-f750d694-fc9f-48e4-ada8-278c3682e55d.jpg)

3. Run the command ```sudo systemctl restart httpd``` to restart Apache

![app server modsecurity sudo restart apache](https://user-images.githubusercontent.com/47866785/166081323-90c6c4cd-1cfa-4d77-90e2-49b7fb30169d.jpg)

4. Make sure the version of modsecurity you installed is at least 2.9 with the command ```sudo yum info mod_security```

![app server modsecurity sudo yum info modsecurity](https://user-images.githubusercontent.com/47866785/166081699-a7d8d8b7-ac56-4772-8a8c-9dfa7c42be05.jpg)

5.
