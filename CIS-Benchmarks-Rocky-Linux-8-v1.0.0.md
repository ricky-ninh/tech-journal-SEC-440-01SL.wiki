

## 1.1.10 Disable USB Storage (Automated)
USB Storage is a way to transfer and store files without the use of network connectivity. The usage of this provides a way for USB-based malware to invade networks.

**Rationale**
Restricting USB storage access on systems will decrease physical attacks for devices and lessen the potential attack vectors for malware.

**Audit**
Run the following commands and make sure the output is as indicated:

```# modprobe -n -v usb-storage
install /bin/true
# lsmod | grep usb-storage
<No output>```