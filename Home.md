Webmin is a Systems Administration tool for Unix systems. It has a web interface where you can use modules such as Bind DNS, DHCP, and Samba Windows File Sharing for your networks. This project is focused on making a test lab guide for server management within the Webmin user interface. The group will implement services like DNS and DHCP to manage a server within Webmin and create test lab guides for others to be able to use.

***

| VM Name  | LAN IP | Description |
| ------------- | ------------- | ------------- |
| fw01  | 192.168.150.1 LAN on 10.200.200.110 WAN | Basic PFSense Firewall |
| client1 (Rocky1) | 192.168.150.20 | Rocky Linux 8, Desktop Environment, Webmin Installed |
| dc1 (Rocky2)  | 192.168.150.10 | Rocky Linux 8, DNS, DHCP |
| fw1 (Rocky3)  | 192.168.150.2 | Rocky Linux 8, DHCP, DNS services allowed |
| app1 (Rocky4) | 192.168.150.30 | Rocky Linux 8 |
| wks-01 |192.168.150.40 | Windows 10 Workstation, DHCP assigned address, Access Samba |

***

# Network Architecture

![SEC 440 Network Architecture](https://user-images.githubusercontent.com/47866785/160761075-74b35c94-886f-4434-b234-1abfbc4f8b7c.png)

***

### DHCP Configuration Using Webmin
* https://docs.google.com/document/d/1tomaU6B8ANK7ZuMR7ukfu9Tpg4pXv5RZJPbf3ey07EU/
### Bind DNS Configuration Using Webmin
* https://docs.google.com/document/d/18nWr50-92da9eM8L9PliqQE45fyi0iXxNBlXYaEobPk/
### Samba Configuration Using Webmin
* https://docs.google.com/document/d/1RMkky79-4XRrY69OexizD6INkNiDkyxrk_8z_qnjQtg/
### Suricata Configuration
* https://docs.google.com/document/d/1Cb7VpguvhbDLyHe1NHye7kJyb_MSvBGbt2Nz2zSq3Nk/
### Squid Proxy Server Configuration Using Webmin
* https://docs.google.com/document/d/1LNO7He4_IadWos-lwYr5JO79VL4F-siZO7HeQg4eKCA/
### How To Recover Deleted Modules in Webmin
* https://docs.google.com/document/d/1QjJMia2uePwyJxyZm_tDukxC7sgTy5D_WpY6gwhdN6M/
### How To Configure Apache
1. Run the command ```sudo dnf install httpd -y``` on your app server.
![app server apache step 1](https://user-images.githubusercontent.com/47866785/162596736-7c415279-ca91-4d46-bdc8-08347f3e3fcf.jpg)
2. Enable Apache with the command ```sudo systemctl enable httpd```

3. Add the Apache service to app1's firewall with the below commands
```
sudo firewall-cmd--add-service=http --permanent
sudo firewall-cmd --add-service=https --permanent
sudo firewall-cmd --reload
```
4. Turn on the Apache service with the command ```sudo systemctl start httpd```
5. Go to client1 and using a GUI web browser, browse to the IP address of your app1 server ```http://192.168.150.30```

***

## Week 10 Project Progress Update
* [Week 10 Project Progress Update](https://github.com/ricky-ninh/tech-journal/wiki/Week-10-Project-Progress-Update)

## Week 11 Project Status Update
* [Week 11 Project Status Update](https://github.com/ricky-ninh/tech-journal/wiki/Week-11-Project-Status-Update)


