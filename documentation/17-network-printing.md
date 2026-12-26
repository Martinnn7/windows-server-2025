## Network Printing

Network printing allows multiple users connected to the same network to access and use a shared printer. Administrators can centrally manage printers, configure printing permissions, and deploy printers to users across the organization.

To set this up, I first installed **Print and Document Services** from the Server Roles section using the Add Roles and Features Wizard.

![Print and Document Services](../images/printer-role.png)

After installation, the **Print Management** console became available under the Tools menu in Server Manager. This console allows administrators to manage printers, drivers, print servers, and deployed printers from one location.

![Print Management](../images/print-management.png)

## Add Printer

To add a printer, I right-clicked **Printers** in the Print Management console and selected **Add Printer**. The Add Printer Wizard appeared, providing different methods for connecting a printer.

In this exercise, I selected the option to add a TCP/IP or Web Services printer by its hostname or IP address. This method is commonly used when connecting to a network printer with a known network address.

![Add a Printer](../images/add-printer.png)

For the printer address, I entered `192.168.254.200` as a sample IP address. Since this address does not belong to an actual printer in my lab, I unchecked **Auto detect** to prevent the wizard from attempting to identify a nonexistent device. This demonstrates the configuration process, but does not establish a working printer connection.

![Printer Address](../images/printer-address.png)

## Add to a Group Policy

To deploy the printer through Group Policy, I right-clicked the printer in Print Management and selected **Deploy with Group Policy**. A window appeared where I could browse for an existing Group Policy Object (GPO) or create a new one.

This feature allows administrators to automatically deploy shared printers to selected users or computers within an Active Directory domain. It simplifies printer configuration and reduces the need to manually add printers on each workstation.

![Add Printer to a Group Policy](../images/printer-gp.png)