## File Sharing

For this activity, I created a new server named LI-SERVER01, which will serve as the File Server. As with the previous servers, I made sure that the IP address and network settings were properly configured and that the server could communicate with the lab.local domain before proceeding.

Once everything was configured, I created a new folder named Data in the C: drive, which will be used for file sharing across the network.

To share the folder, I right-clicked the Data folder and selected Properties > Sharing > Advanced Sharing > Permissions. I then added the Domain Users group to configure access to the shared folder.

![File sharing](../images/file-sharing.png)

After adding Domain Users, I removed the Everyone group from the share permissions to restrict access to the specified group. I also granted Full Control to Domain Users at the share level. However, actual access to the folder will still depend on the permissions configured in the Security tab.

![Full access for Domain Users](../images/full-access.png)

## Security Tab

The Security tab is used to configure NTFS permissions, which determine what users and groups can do with files and folders. When accessing a shared folder over the network, both share permissions and NTFS permissions are evaluated, with the more restrictive effective permissions taking precedence.

For this example, I added the HR1 user and granted Modify permission, allowing the user to read, create, edit, and delete files within the folder, subject to the applicable permissions.

![HR1 permissions](../images/hr1-permission.png)

To verify that file sharing was working correctly, I accessed the shared Data folder from my Windows 11 client and created a new text document.

![Sample Document](../images/sample-document.png)

After creating the document, I returned to LI-SERVER01 and opened the Data folder to check whether the file was successfully saved. The newly created text document appeared in the folder, confirming that file sharing between the Windows 11 client and the File Server was working.

![Shared Document added successfully](../images/shared-folder-success.png)

## Mapping a Network Drive

I returned to my Windows 11 client to map the shared Data folder as a network drive. To do this, I right-clicked the shared folder and selected Show more options > Map Network Drive.

Mapping a network drive allows users to access a shared network folder through an assigned drive letter, making it easier to locate and manage shared files without manually entering the network path each time.

For this example, I assigned the drive letter S: to the shared Data folder.

![Map a network drive](../images/map-drive.png)

After successfully mapping the network drive, the shared folder appeared under This PC as the S: drive. This allows me to access the shared Data folder directly from File Explorer, similar to accessing a local drive.

![S Drive on My PC](image.png)