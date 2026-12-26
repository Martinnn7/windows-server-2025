## Internet Information Services (IIS) Manager

Internet Information Services (IIS) Manager is a Windows Server tool used to host and manage websites and web applications. It allows administrators to configure website settings, security, authentication, and other web server features.

![IIS Manager](../images/iis-manager.png)

## Default Website Page

On the left panel, I expanded **Sites** and selected **Default Web Site**. IIS creates this website by default when the Web Server (IIS) role is installed.

The Default Web Site provides a starting point for hosting web content. Administrators can manage its settings, browse its files, and configure how the website responds to client requests.

![Default Website](../images/default-website.png)

## Authentication

Authentication in IIS determines how users verify their identity when accessing a website. Administrators can enable or disable different authentication methods depending on the website's security requirements.

Common methods include **Anonymous Authentication**, which allows access without providing credentials, and **Windows Authentication**, which uses Windows user accounts to verify users.

![IIS Authentication](../images/authentication.png)

## Default Document

The Default Document feature specifies which file IIS automatically loads when a user accesses a website without providing a specific file name in the URL.

Administrators can add or change the default document, such as `index.html` or `default.htm`, to control the website's landing page. The website files for the Default Web Site are stored in `C:\inetpub\wwwroot` by default.

![Add Default Document](../images/add-default-document.png)