1. To install apache on your app server, run the command ```sudo dnf install httpd -y```

![app server apache step 1](https://user-images.githubusercontent.com/47866785/162596736-7c415279-ca91-4d46-bdc8-08347f3e3fcf.jpg)

2. Enable Apache with the command ```sudo systemctl enable httpd```

![app server apache step 2](https://user-images.githubusercontent.com/47866785/162597700-4911df82-5b0b-43dc-a06b-89f46fa4fd59.jpg)

3. Add the Apache service to your app server's firewall with the below commands
```
sudo firewall-cmd--add-service=http --permanent
sudo firewall-cmd --add-service=https --permanent
sudo firewall-cmd --reload
```
![app server apache step 3 without https](https://user-images.githubusercontent.com/47866785/162598127-a6f3d218-da08-4f9a-9e1b-a7e19adcedc5.jpg)

![app server apache step 3](https://user-images.githubusercontent.com/47866785/162597789-f90e7f0d-71b7-4f64-acbf-d77cc0352768.jpg)

4. Turn on the Apache service with ```sudo systemctl start httpd```

![app server apache step 4](https://user-images.githubusercontent.com/47866785/162597853-68ea1fca-b04e-4f16-a723-f156a73c4f50.jpg)

5. Using a web browser, browse to the IP address of your app1 server ```http://192.168.150.30``` and you should get something similar below.

![app server apache step 5](https://user-images.githubusercontent.com/47866785/162597943-dcd516f8-50e6-4a3d-8bb1-f1dd9523e0b3.jpg)

***
[Back to SEC 440 Unix Test Lab Guide Using Webmin](https://github.com/ricky-ninh/tech-journal-SEC-440-01SL/wiki/Unix-Test-Lab-Guide-Using-Webmin)