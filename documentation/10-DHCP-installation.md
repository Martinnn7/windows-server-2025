## DHCP Installation

The Dynamic Host Configuration Protocol (DHCP) allows devices on a network to automatically obtain IP addresses and other network configuration settings, such as the subnet mask, default gateway, and DNS server addresses.

Before proceeding, I installed the DHCP Server role through the Add Roles and Features Wizard in Server Manager.

![DHCP Role installation](../images/dhcp-server-role.png)

## Add IPv4 Scope

To configure DHCP, I opened the DHCP management tool and authorized the DHCP server in Active Directory. This allows the server to distribute IP addresses within the domain network.

I then right-clicked IPv4 and selected New Scope to create a new address scope. In this example, I named the scope "New Scope."

![New Scope](../images/new-scope.png)

For the IP address range, I specified a range of addresses that could be assigned to devices on the network. I made sure that the selected range did not overlap with IP addresses already assigned to servers or other devices using static IP configurations.

![Address Range](../images/address-range.png)

For the default gateway, I entered the router's IP address (192.168.254.254). This allows devices receiving an IP address through DHCP to communicate with other networks.

![Router Default Gateway](../images/default-gateway.png)

## Adding a reservation

After completing the scope configuration, I created a sample DHCP reservation for a device. A reservation allows DHCP to consistently assign a specific IP address to a device based on its MAC address.

To create one, I right-clicked Reservations and selected New Reservation. I then entered the required information, including the reservation name, IP address, and MAC address.

For the IP address, I selected an address within the DHCP scope that was not already assigned or reserved for another device.

![New reservation](../images/reservation.png)

## Create New Exclusion

I then navigated to the Address Pool section, right-clicked an empty area, and selected New Exclusion Range.

An exclusion range prevents the DHCP server from automatically assigning specified IP addresses to clients. This is useful for keeping certain addresses available for devices that use static IP configurations.

In this example, I created an exclusion for the IP address 192.168.254.213.

![Add an exclusion](../images/add-exclusion.png)