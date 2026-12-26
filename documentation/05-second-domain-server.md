## Second Domain Server

For this server, I will use the name li-dc02-2025. This will serve as the second domain server.

I added the server as a member of lab.local.

![Member of lab.local](../images/member-of.png)

Before promoting li-dc02-2025 to a Domain Controller, I made sure that li-dc-01 and lab.local were reachable.

![Ping check](../images/dc02-ping.png)

After confirming connectivity, I installed the Active Directory Domain Services role using the same settings as the first server.

Once everything was ready, I began promoting the server to a Domain Controller. For this server, I selected the option to add a domain controller to an existing domain (lab.local), which had been set up earlier.

![Add Server to an existing domain](../images/second-domain-controller.png)

After successfully completing the installation and promotion, I now have two Domain Controllers.

![Domain Controllers](../images/domain-controllers.png)

Adding a second domain controller gives redundancy and load balancing in a busy network.

