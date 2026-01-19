

This guide is the best way to setup your IDE to work with ROS and the codebase. There are two kinds of environment, **Local Development Environments**, which are meant to be used on your personal computer for off-boat development, and the **Onsite Development Environment**, which is meant to run on the Raspberry Pi.


![](https://cdn.pixabay.com/photo/2017/10/26/17/51/under-construction-2891888_1280.jpg)


# 1. Local Environment Setup

The way you set up your local environment is platform dependent. There are a million and one ways to get this to work, but the documentation henceforth will describe setups that are known to work. It is suggested that you follow (or at least read through) this guide once in its entirety before choosing to make changes.

#### Summary

1. Download and configure virtualization software in which to run an Ubuntu Server 24.04 LTS instance.
2. Create the virtual machine and install the system to it.
3. Install ROS "Kilted Kaiju."
4. Set up SSH access to the VM from the host machine and configure a code editor to use it.

## 1.1 Install & Configure Virtualization Software

### 1.1.1 Windows

> TODO: Write this section.

### 1.1.2 macOS

The recommended method for running an Ubuntu environment is to use a *virtual machine*. Several options exist, but we will use [UTM](https://getutm.app), a free wrapper around Qemu that makes it easy to manage and connect to virtual machines. You can download it from the project's GitHub page, which is linked on the website.

### 1.1.3 Linux

Since there are a variety of different setups and distributions of Linux, step-by-step instructions will not be provided here. We recommend using KVM paravirtualization for optimal performance, so you may choose to look into [libvirt](https://wiki.archlinux.org/title/Libvirt).

Guides for setting up libvirt/virt-manager on:
* [Ubuntu based hosts.](https://linuxvox.com/blog/install-virt-manager-ubuntu/)
* [Arch based hosts.](https://github.com/choc1024/virt-manager-guide)

If you're using anything else you probably know how to do it yourself.

## 1.2 Creating Ubuntu Virtual Machine

After installing and configuring virtualization software, it is time to create an Ubuntu virtual machine. Begin by downloading an installer image of Ubuntu **Server** 24.04 LTS ("Noble Numbat") from [this page](https://ubuntu.com/download/server).

> [!NOTE]
> The default option for Ubuntu Server on the download page is for x86_64 machines (i.e. 64-bit Intel/AMD processors). If your host machine's architecture differs from this (mainly Apple Silicon Macs and Windows ARM), click the "Alternative architectures" link and select the appropriate architecture.

> [!TIP]
> The reason we choose to use Ubuntu Server is because it comes with significantly fewer packages (and thus overhead) when running on the Pi. Since we choose to configure our own graphical environment on it, we do not need Ubuntu to come with those packages. If you'd like to, there is nothing wrong with installing the full desktop version of Ubuntu inside your virtual machine. This can be useful if you intend on developing in the VM directly instead of using SSH on the host.

Next, create a new virtual machine. The exact process will depend on the host's platform, but take into consideration the following advice:

* Allocate at least 4 GB of RAM to the virtual machine.
* Allocate all available cores to the virtual machine, since it will be building code.
* Approximately 40 GB of storage space should be sufficient.
* For an optimal experience, it should be possible to gain SSH access to your virtual machine from your host system. In most cases, this is the default configuration.

After creating the virtual machine, it is time to begin installing the system. Ubuntu Server's installer is an intuitive keyboard-based TUI. Most options can be left at their defaults.

* Use the default method of automatic network configuration.
* Use the default method of using the entire disk to install the system on.
* Use the minimized installation option to reduce the amount of extra packages installed. 
* When setting up a profile, pick a username and password you'll remember.
* **IMPORTANT**: When prompted to install additional software, select OpenSSH.

After this, the system will complete the installation process. Once it has finished, the installer will prompt you to reboot the system. Do so (and ensure you've removed the installer ISO from the virtual disk slot) to boot into the newly installed system. If everything has gone correctly, you should be greeted with a prompt to log in. If you type the username and password you set during the installation process, you should be greeted with a bash prompt. Congratulations!

> [!NOTE]
> For security purposes, textual shells usually do not display any characters when typing in a password. Rest assured that your input is being recorded, but simply not shown on screen.

## 1.3 Install ROS

It is now time to install ROS on your new system. Just before we do that, however, we will ensure we can access our virtual machine from the host system via SSH.

### 1.3.1 Gaining Access to Virtual Machine Via SSH

#### 1.3.1.1 Windows

> TODO: Write this. If using WSL, this section may not even be necessary.

#### 1.3.1.2 macOS & Linux

Since macOS and the vast majority of Linux distributions already come with an installed and configured version of the OpenSSH client, no additional software needs to be installed. We simply need to obtain the IP address of the virtual machine on the virtual network and then SSH into it.

To find our VM's IP address, run `$ ip addr` in the VM's console. You should see two interfaces, `lo` and another one. Under the address that is NOT `lo`, find the value next to the field `inet`. This is the VM's IP address on the virtual network. It is behind a NAT which is running on your local system, so this IP cannot be used to access the VM outside your host machine.

<img width="1292" height="340" alt="image" src="https://github.com/user-attachments/assets/2751a401-738a-4c29-ad56-5ab8c810ff59" />

On your host system, connect to the VM by issuing `$ ssh <your_username>@<the_ip_we_just_found>`. For example, mine would be `$ ssh thiagoandrade@192.168.122.240`. Note that I did not type the `/24`. You should then be prompted for the user's password -- type it -- and then you will be at a bash prompt. This is the very same bash prompt that exists on the VM's screen, but now it's on your host machine. This is useful in a plethora of ways, many of which are outside of the scope of this document, but the most important thing for right now is it gives you the ability to copy and paste commands into the terminal from your web browser.

> [!TIP]
> Since the IP obtained by the VM is from a DHCP lease, it is technically possible for it to change after some time. It is unlikely to change frequently (if ever), but if you experience errors connecting to the VM over SSH after a while of it working fine, check that its IP address has not changed using the method above.

> I intentionally kept this section light for now since installing ROS is pretty straightforward. TODO: Expand. - TA

## 1.4 Obtaining Source Code



## 1.5 Configuring a Code Editor

### 1.5.1 Visual Studio Code

> TODO: Write this.

### 1.5.2 CLion

CLion is an all-in-one IDE from JetBrains focused on C/C++ development.

> TODO: Ishaan write this. (I don't use CLion sorry)

### 1.5.3 Zed

[Zed](https://zed.dev) is a new high performance open source code editor from the team behind Atom. It supports Windows, macOS, and Linux. Download and install it according to [their instructions](https://zed.dev/download).

Zed comes with native support for development on SSH hosts. Click on "Open recent project" or the folder name if one is open (or Crtl+Command+O on Mac, Crtl+Alt+Shift+O on others) to open a remote folder. It will then ask you to enter the SSH command you use to access the system. Use the very same command you used to enter the shell in Section 1.3.1. Enter your password.

You will probably be in restricted mode when you enter the folder. Click on the "Restricted Mode" button on the top left to exit it. Language servers will then start and you are good to go. You should have syntax highlighting, completion, and errors courtesy of `clangd`.

## 1.6 Troubleshooting

> TODO: Write this as we have issues.