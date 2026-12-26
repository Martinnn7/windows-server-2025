## Creating an Organizational Unit

An Organizational Unit (OU) is used to organize users, groups, and other objects within a domain. It also allows administrators to manage and apply policies to specific users or groups.

To create an Organizational Unit, I right-clicked the domain name and selected New > Organizational Unit. In this case, I created an OU named HR.

![HR Organizational Unit](../images/hr-unit.png)

I then created a new user in the HR Organizational Unit by right-clicking the HR folder and selecting New > User. I named the user HR1.

![New HR User](../images/new-hr-user.png)

Clicking Next prompted me to configure the initial password. In this case, I selected the **Password never expires** option.

![alt text](../images/set-password.png)

## Creating a group

I created a new group named HR Group. This group will be used to organize HR users and make it easier to manage their access to shared resources.

![HR Group creation](../images/hr-group.png)

## Adding Members to a group

I then added the user I created (HR1) to the HR Group. To do this, I opened the user's Properties, selected the Member Of tab, clicked Add, and searched for the HR Group.

![Add HR1 to HR Group](../images/add-group-member.png)

## Copy a user

Instead of creating a new user and manually configuring all the settings, I can copy an existing user and rename the new account. This copies many of the original user's settings and group memberships, although some details may still need to be configured separately. In this case, I created a copy of the existing user and named the new account HR2.

![Copy a user](../images/copy-user.png)

## Moving a Computer to an Organizational Unit

I will move the newly created computer (Li-Client01) to the IT Organizational Unit. To do this, I went on Computers and right-click the computer I want to move and select Move, then from there, I can select where I want to move it to. Alternatively, dragging and dropping also works.

![Move Computer to IT Organizational Unit](../images/move-a-computer.png)