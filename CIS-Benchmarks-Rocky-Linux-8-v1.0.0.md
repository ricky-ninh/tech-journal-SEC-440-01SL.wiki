### 1.2.3 Ensure package manager repositories are configured (Manual)

**Rationale**
If a system's package repositories are configured incorrectly, important patches may not be identified or a compromised or rogue repository can introduce compromised software.


**Audit**
Run ```dnf repolist``` to make sure that repositories are configured correctly. The output may vary depending on the repositories that are currently installed and configured on the system.

![image](https://user-images.githubusercontent.com/47866785/166199620-7f940a07-6394-4c28-8f1d-a3c2943ed00b.png)

For repositories that are in use, inspect the configuration files to make sure all settings are correctly applied with 

```cat /etc/yum.repos.d/Rocky-Base.repo```

![image](https://user-images.githubusercontent.com/47866785/166200434-c1101bf8-1a4e-4dd2-a265-3dbee09b0f5e.png)








