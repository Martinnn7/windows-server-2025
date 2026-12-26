## Windows Server Backup

Windows Server includes a built-in backup feature called Windows Server Backup, which allows administrators to create backups of important files, folders, system states, and entire server volumes.

Backing up a server is important because it helps protect critical data and allows administrators to recover systems in case of hardware failure, accidental file deletion, system corruption, malware attacks, or other unexpected incidents. For a Domain Controller, backups are especially important because they can help restore Active Directory information, including domain users, groups, and configurations.

For this activity, I used my primary Domain Controller (LI-DC01-2025) and installed the Windows Server Backup feature through the Add Roles and Features Wizard in Server Manager.

![Windows Backup](../images/windows-server-backup.png)

## Schedule a Backup or Backup Once

After installing the feature, I opened Windows Server Backup from the Tools tab in Server Manager. From there, I selected Local Backup, where I could choose between Backup Schedule and Backup Once.

**Backup Schedule** allows administrators to configure automatic backups that run at specified times. This is useful for maintaining regular backups without requiring manual intervention.

**Backup Once** allows administrators to perform a one-time backup whenever needed. In this example, I selected Backup Once to manually start the backup process.

![Backup Wizard](../images/backup-wizard.png)

Using the built-in Windows Server Backup feature is one way to protect server data. However, administrators can also use third-party backup solutions that provide additional capabilities, such as centralized backup management, cloud storage, automated backup monitoring, off-site replication, and more advanced recovery options.

Some examples of third-party backup solutions include Veeam Backup & Replication, Acronis Cyber Protect, and NAKIVO Backup & Replication.

Regardless of the backup solution used, it is important to follow a regular backup schedule and periodically test backup restoration to ensure that data can be recovered when needed.