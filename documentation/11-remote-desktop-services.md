## Remote Desktop

To configure Remote Desktop, I opened the Remote settings and enabled the Remote Desktop option. After enabling it, I clicked Remote Desktop Users and added the RDP Users group I previously created. This allows members of the group to access the server remotely.

![alt text](../images/remote-settings.png)


I then proceeded to my LI-SERVER01 machine to install Remote Desktop Services using the application mode. This allows users to access individual applications hosted on the server without needing to be members of the Administrators group.

![Remote desktop installation on Server01](../images/remote-installation.png)

After completing the installation, the Remote Desktop Services management options became available. In this example, I added Disk Cleanup to the list of RemoteApp programs. Remote Desktop Services allows users to access applications hosted on the server remotely.

![Remote Services](../images/remote-desktop-environment.png)

## Configure Website Settings

I went to the Collections tab and selected Edit Deployment Properties from the dropdown menu in the upper-right corner. In the deployment properties wizard, I navigated to the Certificates tab and created a new certificate.

In this example, I named the certificate li-server01 and saved the certificate file in the Administrator.LAB folder.

![Add a new Certificate](../images/new-certificate.png)

## Selecting Existing Certificate

After creating the certificate, I returned to the deployment properties wizard. I selected each role service individually and chose Select Existing Certificate to apply the certificate I had previously created.

![Select Existing Certificate](../images/select-existing-certificate.png)

![Select Existing Certificate Wizard](../images/select-certificate-wizard.png)

## Remote Server Testing

To test the Remote Desktop Web Access functionality, I opened a web browser on LI-SERVER01 and navigated to [https://localhost/rdweb](https://localhost/rdweb).

I then logged in using my domain administrator credentials. After successfully signing in, the Remote Desktop Web Access page displayed the applications configured for remote access.

In this example, I selected Calculator to test whether the application could be launched through the RemoteApp environment.

![Remote Desktop Web Access](../images/rd-web-access.png)