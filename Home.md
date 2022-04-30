Welcome to the tech-journal-SEC-440-01SL wiki!

# Unix Test Lab Guide Using Webmin

Webmin is a Systems Administration tool for Unix systems. It has a web interface where you can use modules such as Bind DNS, DHCP, and Samba Windows File Sharing for your networks. This project is focused on making a test lab guide for server management within the Webmin user interface. The group will implement services like DNS and DHCP to manage a server within Webmin and create test lab guides for others to be able to use.

***

| VM Name  | LAN IP | Description |
| ------------- | ------------- | ------------- |
| fw01  | 192.168.150.1 LAN on 10.200.200.110 WAN | Basic PFSense Firewall |
| client1 (Rocky1) | 192.168.150.20 | Rocky Linux 8, Linux Desktop Environment, Webmin Installed, Samba |
| dc1 (Rocky2)  | 192.168.150.10 | Rocky Linux 8, DNS, DHCP, Webmin Installed |
| fw1 (Rocky3)  | 192.168.150.2 | Rocky Linux 8 |
| app1 (Rocky4) | 192.168.150.30 | Rocky Linux 8, Webmin Installed, Apache, Modsecurity, Squid |
| wks-01 |192.168.150.40 | Windows 10 Workstation, DHCP assigned address, Access Samba |

***

# Network Architecture

![SEC 440 Network Architecture](https://user-images.githubusercontent.com/47866785/160761075-74b35c94-886f-4434-b234-1abfbc4f8b7c.png)

***

### How To Install GNOME on Rocky Linux
* https://docs.google.com/document/d/1vejDy0X88VP3mohle6Re37Bbw0ZeUW7eiQ5rUkb-9sA/
### How To Install Webmin on Rocky Linux
* https://docs.google.com/document/d/17RcVS2441jfC58X7Bj7R1ZtjJlQQ5MJ2pqn56OvXGmg/
### How To Install Webmin Modules
* [How To Install Webmin Modules](https://github.com/ricky-ninh/tech-journal-SEC-440-01SL/wiki/How-To-Install-Webmin-Modules)
### Configuring Apache Web Server
* [Configuring Apache Web Server](https://github.com/ricky-ninh/tech-journal-SEC-440-01SL/wiki/Configuring-Apache-Web-Server)
### DHCP Configuration Using Webmin
* https://docs.google.com/document/d/1tomaU6B8ANK7ZuMR7ukfu9Tpg4pXv5RZJPbf3ey07EU/
### Bind DNS Configuration Using Webmin
* https://docs.google.com/document/d/18nWr50-92da9eM8L9PliqQE45fyi0iXxNBlXYaEobPk/
### ModSecurity Configuration 
* [ModSecurity Configuration](https://github.com/ricky-ninh/tech-journal-SEC-440-01SL/wiki/ModSecurity-Configuration)
### Samba Configuration Using Webmin
* https://docs.google.com/document/d/1RMkky79-4XRrY69OexizD6INkNiDkyxrk_8z_qnjQtg/
### DNS RPZ Configuration
* https://docs.google.com/document/d/18p1XYILoIz5deMs53yoVe5o2giiOwhmS0qX86P2fbIg/
### Suricata Configuration
* https://docs.google.com/document/d/1Cb7VpguvhbDLyHe1NHye7kJyb_MSvBGbt2Nz2zSq3Nk/
### Squid Proxy Server Configuration Using Webmin
* https://docs.google.com/document/d/1LNO7He4_IadWos-lwYr5JO79VL4F-siZO7HeQg4eKCA/
### Common Webmin Errors
* [Errors You May Run Into](https://github.com/ricky-ninh/tech-journal-SEC-440-01SL/wiki/Errors-You-May-Run-Into)

***

# Project Progress Updates

## Week 10 Project Progress Update
* [Week 10 Project Progress Update](https://github.com/ricky-ninh/tech-journal/wiki/Week-10-Project-Progress-Update)

## Week 11 Project Status Update
* [Week 11 Project Status Update](https://github.com/ricky-ninh/tech-journal/wiki/Week-11-Project-Status-Update)

## Week 12 Project Status Update
* [Week 12 Project Status Update](https://github.com/ricky-ninh/tech-journal-SEC-440-01SL/wiki/Week-12-Project-Status-Update)

## Week 14 Progress Update 
* [Week 14 Progress Update](https://github.com/ricky-ninh/tech-journal-SEC-440-01SL/wiki/Week-14-Progress-Update)



