**Note: You should install ModSecurity on the server that's hosting Apache as you will need Apache for this**
1. Update the packages by running the command ```sudo dnf update``` 

![app server modsecurity sudo dnf update repo](https://user-images.githubusercontent.com/47866785/166083216-82184f54-f8d3-4262-aec3-5d52d09c88d1.jpg)


2. Run the command ```sudo dnf config-manager --set-enabled powertools``` to install the required build tools

![app server modsecurity sudo dnf config manager](https://user-images.githubusercontent.com/47866785/166083360-39c1066b-6f48-4ba9-8ff2-b033cb2b8a50.jpg)

3. Install additional repositories with these commands:

```sudo dnf install epel-release -y```

```sudo dnf install https://rpms.remirepo.net/enterprise/remi-release-8.rpm -y```

```sudo dnf config-manager --set-enabled remi```

4.