## Containers

Windows Containers provide lightweight virtualization by isolating applications and their dependencies from the host operating system. Unlike traditional virtual machines, containers share the host OS kernel, making them more resource-efficient. Docker is a commonly used platform for managing and running containers.

To install the feature, I opened **Add Roles and Features**, navigated to the **Features** tab, and selected **Containers**.

![Install the Container Feature](../images/container.png)

After installation, I restarted the server and opened PowerShell as an administrator. I then ran the commands to download and execute the Docker installation script from GitHub. The first command uses `Invoke-WebRequest` to retrieve the script, while the second runs the downloaded script to install Docker.

![Docker Installation](../images/install-docker.png)

## Pull an Image of a Windows Server (Nano Server)

To run Nano Server as a container, I used Docker to pull its image. A container image is a packaged template that contains the files and components needed to create a container.

Nano Server is a lightweight installation option for Windows Server, designed for specific workloads and minimal resource usage. It does not provide the full desktop experience available in Windows Server Desktop Experience.

I then ran another command to start the Nano Server container and opened a command prompt session inside it.

![Nanoserver Installation](../images/nanoserver.png)

After opening the command prompt, I ran `ipconfig` to view the container's network configuration. The output showed a separate network environment from the host server, demonstrating that the container operates in an isolated environment.

From this command prompt, I can execute commands and test basic network configuration within the container. Nano Server containers are useful for running lightweight applications and services without requiring a separate virtual machine.

![Nanoserver Environment](../images/nanoserver-cmd.png)