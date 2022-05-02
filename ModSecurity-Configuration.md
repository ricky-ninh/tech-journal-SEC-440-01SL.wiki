ModSecurity is an open source firewall. It provides protection from web applications attacks and allows for HTTP traffic monitoring, logging and access control.

Remember when installing anything, always use least privilege and use a sudo user.

**Note: You should install ModSecurity on the server that's hosting Apache as you will need Apache for this**

1. Update the packages by running the command ```sudo dnf update``` 

![app server modsecurity sudo dnf update repo](https://user-images.githubusercontent.com/47866785/166083216-82184f54-f8d3-4262-aec3-5d52d09c88d1.jpg)


2. Run the command ```sudo dnf config-manager --set-enabled powertools``` to install the required build tools

![app server modsecurity sudo dnf config manager](https://user-images.githubusercontent.com/47866785/166083360-39c1066b-6f48-4ba9-8ff2-b033cb2b8a50.jpg)

3. Install additional repositories with these commands:

```sudo dnf install epel-release -y```

```sudo dnf install https://rpms.remirepo.net/enterprise/remi-release-8.rpm -y```

```sudo dnf config-manager --set-enabled remi```

![image](https://user-images.githubusercontent.com/47866785/166083532-dc008c65-b85e-4d8c-83ac-f48776773ded.png)

![image](https://user-images.githubusercontent.com/47866785/166083552-b62479f2-265a-4240-9df1-63f67983798e.png)

![image](https://user-images.githubusercontent.com/47866785/166083640-e01f553a-4992-461b-b9cd-00aa526f841f.png)

![image](https://user-images.githubusercontent.com/47866785/166083622-e1d62890-acc2-47ce-935c-32df0ffe5e64.png)

![image](https://user-images.githubusercontent.com/47866785/166084318-801b6ea7-8b0a-4144-95e3-d5bd7b339ae0.png)

4. Run the command ```sudo dnf install gcc-c++ flex bison yajl curl-devel curl zlib-devel pcre-devel autoconf automake git curl make libxml2-devel pkgconfig libtool httpd-devel redhat-rpm-config git wget openssl openssl-devel vim GeoIP-devel doxygen yajl-devel libmaxminddb libmaxminddb-devel GeoIP-devel lmdb lmdb-devel ssdeep-devel lua-devel perl-File-Path -y``` to install the required dependencies

![image](https://user-images.githubusercontent.com/47866785/166084194-52683e3f-b2e2-4e2e-957c-6538e38de511.png)

5. Run the command ```sudo mkdir ~/modsec``` to create a temporary directory to store the source tarballs 

![image](https://user-images.githubusercontent.com/47866785/166084419-4b209c16-17e8-450b-bd25-1d56dbcb4956.png)

6. Run the command ```cd ~/modsec``` to go into the modsec directory. 

Run the command ```wget -P ~/modsec https://github.com/SpiderLabs/ModSecurity/releases/download/v3.0.5/modsecurity-v3.0.5.tar.gz``` to download the ModSecurity source code

![image](https://user-images.githubusercontent.com/47866785/166084610-20631f17-37d2-439f-bf60-c0f27b4ab935.png)

![image](https://user-images.githubusercontent.com/47866785/166084655-a9fb77cd-0cad-4b53-905a-8652211d0991.png)

7. Run the command ```sudo tar xzf modsecurity-v3.0.5.tar.gz``` to extract the ModSecurity source code 

![image](https://user-images.githubusercontent.com/47866785/166084690-3b41d899-d5c4-47ee-9c46-0be73c8b0448.png)

8. Run the command ```cd modsecurity-v3.0.5.tar.gz``` to go to the modsecurity source directory. 

Run the command ```sudo ./build.sh``` to configure modsecurity to adapt it to your linux system and see if there's any required dependency that is missing

![image](https://user-images.githubusercontent.com/47866785/166084781-550310a8-9900-4a35-9ef9-9e10cf0af567.png)

![image](https://user-images.githubusercontent.com/47866785/166084962-5e28cfa1-7230-4b12-ba6e-34436f5c75e8.png)

You can ignore the **fatal:** messages

9. Run the command ```sudo ./configure --with-maxmind=no``` to fix any dependency issue just in case there is any

![image](https://user-images.githubusercontent.com/47866785/166085145-bb87a930-5355-45f0-8199-847b6a36afa6.png)

10. Run the commands ```sudo make``` and ```sudo make install``` to compile and install ModSecurity on Rocky Linux 8

![image](https://user-images.githubusercontent.com/47866785/166085177-b0000f9d-dc02-4946-bd02-e07a54376d61.png)

![image](https://user-images.githubusercontent.com/47866785/166085793-8a78e1d6-bd25-4d42-888a-ba1c3cbe1752.png)

11. Go back to the root directory with the command ```cd ~``` and clone the git repository for the ModSecurity Apache connector with the command ```sudo git clone https://github.com/SpiderLabs/ModSecurity-apache```

![image](https://user-images.githubusercontent.com/47866785/166086090-397b6962-6d5e-4b01-a62b-bf57227d6410.png)

12. Run the command ```cd ModSecurity-apache``` to go into the ModSecurity-apache directory.
Once you're there, run the commands ```sudo ./autogen.sh ```, ```sudo ./configure --with-libmodsecurity=/usr/local/modsecurity/```, ```sudo make```, and ```sudo make install``` to compile and install the ModSecurity-apache repository

![image](https://user-images.githubusercontent.com/47866785/166086131-bccfcbb5-56ce-456b-9bd2-66db3067d2e3.png)

![image](https://user-images.githubusercontent.com/47866785/166086415-b3eca2a6-0acd-45a1-90b7-1fcf53f86ee9.png)

![image](https://user-images.githubusercontent.com/47866785/166088184-89c5756d-1229-45a0-9a78-188b13dfe365.png)

![image](https://user-images.githubusercontent.com/47866785/166088237-221c77ac-6c67-457e-a3d9-53b03daf5f83.png)

