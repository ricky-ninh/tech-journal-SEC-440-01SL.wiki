This week, I worked on setting up DNS RPZ, Suricata, and Squid Proxy Server. I ran into issues with Suricata where Suricata couldn't find the interface of client1 where I'm hosting Webmin. I have to work on getting DNS RPZ  Suricata isn’t able to retrieve logs of the stock ruleset even though I set it to point to the interface of client1. The error message is below.
![image](https://user-images.githubusercontent.com/47866785/163660339-0b1e3a40-d8ac-4de0-96c4-230974df23ec.png)

Following the DNS RPZ guide, I’m unable to create the blocked zones file and create the script file for the updated blacklist. I'm not sure if I previously set up BIND DNS as root on dc1 and if that is causing the errors when creating those files.

![image](https://user-images.githubusercontent.com/47866785/163660412-924ba3e4-5bdc-462e-8d16-cb460b3d814f.png)

![image](https://user-images.githubusercontent.com/47866785/163660469-2146db63-39b2-4a93-ae11-f7d74095a7f4.png)


Once I get DNS RPZ and Suricata working and figure out how to set up SSL proxy and show logs for it using Squid, then I’ll work on setting up modsecurity and work on configuring CIS benchmarks for Rocky Linux.