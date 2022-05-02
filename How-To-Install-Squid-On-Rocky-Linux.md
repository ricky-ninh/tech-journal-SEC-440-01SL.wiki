Remember when installing anything, always use least privilege and use a sudo user.
Use the command line in Webmin by clicking on the command line terminal icon

1. Run the command ```sudo dnf install squid```

![image](https://user-images.githubusercontent.com/47866785/166191357-b1c0d84a-51c0-4ed7-9802-6f35259875e8.png)

2. Run the command ```sudo systemctl enable --now squid``` to make sure Squid is running and enabled to start automatically

![image](https://user-images.githubusercontent.com/47866785/166191712-f87da699-bbfd-46aa-8779-828844644d02.png)

3. Run the command ```sudo nano /etc/squid/squid.conf``` to make configuration changes to the Squid configuration file

![image](https://user-images.githubusercontent.com/47866785/166192020-7c04fd9b-6fb1-4dbe-a3ab-2b04cc01d509.png)

4. Add Squid as a service to the firewall with the command ````sudo firewall-cmd --add-service=squid --permanent```
Don't forget the permanent flag or it won't work.

![image](https://user-images.githubusercontent.com/47866785/166192569-917b350d-2dec-4f61-8c9a-cc08399cbe4a.png)

5. Reload the firewall with the command ```sudo firewall-cmd --reload``` to make sure changes are applied

![image](https://user-images.githubusercontent.com/47866785/166192701-551002fa-1a33-45eb-8aa1-2f0feb8ca4d5.png)

6. Run the command ```sudo firewall-cmd --list-all``` to see if it’s there

![image](https://user-images.githubusercontent.com/47866785/166192775-dfd339bd-4018-4857-b3ec-56b848ed6e45.png)


