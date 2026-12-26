## File Server Resource Manager

File Server Resource Manager (FSRM) is a Windows Server feature that helps administrators manage and monitor data stored on file servers. It provides tools for setting storage limits, controlling file types, and managing disk space usage on shared folders.

To get started, I installed FSRM through **Add Roles and Features** by selecting it under the File and Storage Services role.

![File Server Resource Manager Installation](../images/file-server-manager.png)

## Create Quota Template

A quota template defines the storage limit that can be applied to a folder. FSRM provides predefined templates, but administrators can also create custom ones.

To create a custom template, I selected **Quota Templates** from the left panel and clicked **Create Quota Template**. I configured the template with a **50 GB storage limit** to restrict the amount of data users can store.

![Quota Template](../images/quota-template.png)

## Create Quota

After creating the template, I applied it to a folder by navigating to the **Quotas** tab and selecting **Create Quota**. In the pop-up window, I selected the `C:\Data` folder as the quota path and chose the 50 GB template.

This applies the storage limit to the Data folder and helps prevent it from consuming excessive disk space.

![Create new Quota](../images/add-quota.png)

## Create File Screen

File screening allows administrators to control which file types users can save on a folder. This is useful for restricting potentially unwanted files, such as executable files, and enforcing file storage policies.

To configure file screening, I opened the **File Screens** tab and selected **Create File Screen**. I set the path to the `C:\Data` folder and selected **Block Executable Files** from the available templates.

This prevents users from storing file types covered by the selected screening template in the Data folder.

![File Screen](../images/file-screen.png)