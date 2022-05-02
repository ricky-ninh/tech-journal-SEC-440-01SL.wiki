### 1.2.1 Ensure GPG Keys are configured (Manual)

The RPM Package Manager implements GPG key signing to verify package integrity during and after installaion.

**Rationale**
It's important to make sure that updates are received from a valid source to protect against spoofing that could lead to accidentally installing malware on the system. Always verify the GPG keys are configured correctly for your system.

**Audit**
* List all GPG key URLS

Each repository should have a _gpgkey_ with a URL pointing to the location of the GPG key, either local or remote.

```# grep -r gpgkey /etc/yum.repos.d/* /etc/dnf/dnf.conf

* List installed GPG keys

### 1.2.3 Ensure package manager repositories are configured (Manual)

**Rationale**
If a system's package repositories are configured incorrectly, important patches may not be identified or a compromised or rogue repository can introduce compromised software.


**Audit**
Run ```dnf repolist``` to make sure that repositories are configured correctly. The output may vary depending on the repositories that are currently installed and configured on the system.

![image](https://user-images.githubusercontent.com/47866785/166199620-7f940a07-6394-4c28-8f1d-a3c2943ed00b.png)

For repositories that are in use, inspect the configuration files to make sure all settings are correctly applied with 

```cat /etc/yum.repos.d/Rocky-Base.repo```

![image](https://user-images.githubusercontent.com/47866785/166200434-c1101bf8-1a4e-4dd2-a265-3dbee09b0f5e.png)








