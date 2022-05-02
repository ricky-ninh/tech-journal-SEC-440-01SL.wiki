These Benchmarks are from the Official CIS Benchmarks Rocky Linux 8 Guide.

You can learn more and download them at the [CIS Website](https://www.cisecurity.org/cis-benchmarks/)

[CIS Benchmarks Rocky Linux 8 v1.0.0](https://drive.google.com/file/d/11fWY0FarjiYvbrfcWzJf84uTASe8a4vQ/)


### 1.1.10 Disable USB Storage (Automated)
USB Storage is a way to transfer and store files without the use of network connectivity. The usage of this provides a way for USB-based malware to invade networks.

**Rationale**

Restricting USB storage access on systems will decrease physical attacks for devices and lessen the potential attack vectors for malware.

**Audit**

Run the following commands and make sure the output is as indicated:

```
# modprobe -n -v usb-storage

install /bin/true

# lsmod | grep usb-storage

<No output>
```

**Remediation**

Edit or create a file in the ```/etc/modprobe.d``` directory ending in ```.conf```
Example: vim /etc/modprobe.d/usb_storage.conf and add the following line:

```install usb-storage /bin/true```

Run the following command to unload the usb-storage module:

```rmmod usb-storage```

### 1.2.3 Ensure package manager repositories are configured (Manual)

**Rationale**
If a system's package repositories are configured incorrectly, important patches may not be identified or a compromised or rogue repository can introduce compromised software.


**Audit**
Run ```dnf repolist``` to make sure that repositories are configured correctly. The output may vary depending on the repositories that are currently installed and configured on the system.

![image](https://user-images.githubusercontent.com/47866785/166199620-7f940a07-6394-4c28-8f1d-a3c2943ed00b.png)

For repositories that are in use, inspect the configuration files to make sure all settings are correctly applied with 

```cat /etc/yum.repos.d/Rocky-Base.repo```

![image](https://user-images.githubusercontent.com/47866785/166200434-c1101bf8-1a4e-4dd2-a265-3dbee09b0f5e.png)

**Remediation**

Configure your package manager repositories according to the site policy.

### 1.3.1 Ensure AID is installed (Automated)

Advanced Intrusion Detection Environment (AIDE) is a intrusion detection tool that uses predefined rules to check the integrity of files and directories in the Linux operating system. AIDE has its own database to check the integrity of files and directories.

**Rationale**
By monitoring the filesystem state, compromised files can be detected to prevent or limit the exposure of accidental or malicious misconfigurations or modified binaries.

**Audit**
Run the command to verify that AIDE is installed

```
# rpm -q aide

aide-<version>
```

**Remediation**
Run the following command to install AIDE

```dnf install aide```

Configure AIDE as appropriate for your environment

To initialize ADIE, run the following commands

```
# aide --init

# mv /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz
```


