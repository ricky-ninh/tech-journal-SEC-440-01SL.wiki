## 1.1.10 Disable USB Storage (Automated)
USB Storage is a way to transfer and store files without the use of network connectivity. The usage of this provides a way for USB-based malware to invade networks.

**Rationale**
Restricting USB storage access on systems will decrease physical attacks for devices and lessen the potential attack vectors for malware.

**Audit**
Run the following commands and make sure the output is as indicated:

```# modprobe -n -v usb-storage```

```install /bin/true```

```# lsmod | grep usb-storage```

```<No output>```

![image](https://user-images.githubusercontent.com/47866785/166185200-a7d1629c-8ea9-44c8-bc01-c5de43084a4d.png)


**Remediation**
Edit or create a file in the ```/etc/modprobe.d``` directory ending in ```.conf```

Example: ```vim /etc/modprobe.d/usb_storage.conf``` and add the following line:

```install usb-storage /bin/true```

Run the following command to unload the usb-storage module:

```rmmod usb-storage```
