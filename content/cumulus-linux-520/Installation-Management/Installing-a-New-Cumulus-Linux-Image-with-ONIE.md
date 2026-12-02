---
title: Installing a New Cumulus Linux Image with ONIE
author: NVIDIA
weight: 40
toc: 3
---
{{%notice warning%}}
The default password for the *cumulus* user account is `cumulus`. The first time you log into Cumulus Linux, you **must** change this default password. Be sure to update any automation scripts before installing a new image. Cumulus Linux provides command line options to change the default password automatically during the installation process. Refer to [ONIE Installation Options](#onie-installation-options).
{{%/notice%}}

You can install a new Cumulus Linux image using {{<exlink url="https://opencomputeproject.github.io/onie/" text="ONIE">}}, an open source project (equivalent to PXE on servers) that enables the installation of network operating systems (NOS) on bare metal switches.

Before you install Cumulus Linux, the switch can be in two different states:

- The switch does not contain an image (the switch is only running ONIE).
- Cumulus Linux is already on the switch but you want to use ONIE to reinstall Cumulus Linux or upgrade to a newer version.

The sections below describe some of the different ways you can install the Cumulus Linux image. Steps show how to install directly from ONIE (if no image is on the switch) and from Cumulus Linux (if the image is already on the switch). For additional methods to find and install the Cumulus Linux image, see the {{<exlink url="http://opencomputeproject.github.io/onie/design-spec/discovery.html" text="ONIE Design Specification">}}.

You can download a Cumulus Linux image from the {{<exlink url="https://enterprise-support.nvidia.com/s/downloads" text="NVIDIA Enterprise support portal">}}.

{{%notice warning%}}
Installing the Cumulus Linux image is destructive; the installation does not save configuration files on the switch; copy them to a different server before installing.
{{%/notice%}}

In the following procedures:

- You can name your Cumulus Linux image using any of the
{{<exlink url="http://opencomputeproject.github.io/onie/design-spec/discovery.html#default-file-name-search-order" text="ONIE naming schemes">}}.
- Run the `sudo onie-install -h` command to show the ONIE installer options.

## Install Using a DHCP/Web Server With DHCP Options

To install Cumulus Linux using a DHCP or web server *with* <span class="a-tooltip">[DHCP](## "Dynamic Host Configuration Protocol")</span> options, set up a DHCP/web server on your laptop and connect the eth0 management port of the switch to your laptop. After you connect the cable, the installation proceeds as follows:

1. The switch boots up and requests an IP address (DHCP request).
2. The DHCP server acknowledges and responds with DHCP option 114 and the location of the installation image.
3. ONIE downloads the Cumulus Linux image, installs, and reboots.

   You are now running Cumulus Linux.

{{< img src = "/images/cumulus-linux/install-image-onie-dhcp.png" >}}

{{%notice note%}}
The most common way is to send DHCP option 114 with the entire URL to the web server (this can be the same system). However, there are other ways you can use DHCP even if you do not have full control over DHCP. See the ONIE user guide for information on {{<exlink url="https://opencomputeproject.github.io/onie/design-spec/discovery.html#partial-installer-urls" text="partial installer URLs">}} and {{<exlink url="https://opencomputeproject.github.io/onie/user-guide/index.html#advanced-dhcp-2-vivso" text="advanced DHCP options">}}; both articles list more supported DHCP options.
{{%/notice%}}

The following shows an example DHCP configuration with an {{<exlink url="http://www.isc.org/downloads/dhcp/" text="ISC DHCP server">}}:

```
subnet 172.0.24.0 netmask 255.255.255.0 {
  range 172.0.24.20 172.0.24.200;
  option default-url = "http://172.0.24.14/onie-installer-x86_64";
}
```

The following shows an example DHCP configuration with {{<exlink url="http://www.thekelleys.org.uk/dnsmasq/doc.html" text="dnsmasq">}} (static address assignment):

```
dhcp-host=sw4,192.168.100.14,6c:64:1a:00:03:ba,set:sw4
dhcp-option=tag:sw4,114,"http://roz.rtplab.test/onie-installer-x86_64"
```

If you do not have a web server, you can use {{<exlink url="https://www.apachefriends.org/index.html" text="this free Apache example">}}.

## Install Using a DHCP/Web Server without DHCP Options

Follow the steps below if you can log into the switch on a serial console (ONIE), or log in on the console or with ssh (Install from Cumulus Linux).

{{< tabs "TabID75 ">}}
{{< tab "Install from ONIE ">}}

1. Place the Cumulus Linux image in a directory on the web server.

2. [Boot into ONIE install mode](#boot-into-onie-install-mode)

3. Run the `onie-nos-install` command:

    ```
    ONIE:/ #onie-nos-install http://10.0.1.251/path/to/cumulus-install-x86_64.bin
    ```

{{< /tab >}}
{{< tab "Install from Cumulus Linux ">}}

{{< tabs "TabID86 ">}}
{{< tab "NVUE Commands ">}}

1. Place the Cumulus Linux image in a directory on the web server.

2. From the Cumulus Linux command prompt, run the `nv action install system image onie <image> force activate reboot` command. This command installs the Cumulus Linux image without prompts and reboots the switch.

```
cumulus@switch:~$ nv action install system image onie http://10.0.1.251/cumulus-linux-5.20.0-mlx-amd64.bin force activate reboot 
Action executing ... 
Installing ONIE image 
Action executing ... 
ONIE install completed successfully 
Action succeeded 
```

{{< /tab >}}
{{< tab "ONIE Commands ">}}

1. Place the Cumulus Linux image in a directory on the web server.

2. From the Cumulus Linux command prompt, run the `onie-install` command, then reboot the switch.

```
cumulus@switch:~$ sudo onie-install -a -i http://10.0.1.251/path/to/cumulus-install-x86_64.bin
```

{{< /tab >}}
{{< /tabs >}}

{{< /tab >}}
{{< /tabs >}}

## Install Using a Web Server With no DHCP

Follow the steps below if you can log into the switch on a serial console (ONIE), or you can log in on the console or with ssh (Install from Cumulus Linux) but *no* DHCP server is available.

{{%notice note%}}
You need a console connection to access the switch; you cannot perform this procedure remotely.
{{%/notice%}}

{{< tabs "TabID111 ">}}
{{< tab "Install from ONIE ">}}

1. [Boot into ONIE install mode](#boot-into-onie-install-mode)

2. ONIE is in *{{<exlink url="http://opencomputeproject.github.io/onie/design-spec/discovery.html#installer-discovery-methods" text="discovery mode">}}*. You must disable discovery mode with the following command:

    ```
    onie# onie-discovery-stop
    ```

    On older ONIE versions, if the `onie-discovery-stop` command is not supported, run:

    ```
    onie# /etc/init.d/discover.sh stop
    ```

3. Assign a static address to eth0 with the `ip addr add` command:

    ```
    ONIE:/ #ip addr add 10.0.1.252/24 dev eth0
    ```

4. Place the Cumulus Linux image in a directory on your web server.

5. Run the installer manually (because there are no DHCP options):

    ```
    ONIE:/ #onie-nos-install http://10.0.1.251/path/to/cumulus-install-x86_64.bin
    ```

{{< /tab >}}
{{< tab "Install from Cumulus Linux ">}}

{{< tabs "TabID161 ">}}
{{< tab "NVUE Commands ">}}

1. Place the Cumulus Linux image in a directory on your web server.

2. If necessary, assign a static address to eth0. Refer to {{<link url="Quick-Start-Guide/#wired-ethernet-management" text="Wired Ethernet Management">}}.

3. From the Cumulus Linux command prompt, run the `nv action install system image onie <image> force activate reboot` command. This command installs the Cumulus Linux image without prompts and reboots the switch.

```
cumulus@switch:~$ nv action install system image onie http://10.0.1.251/cumulus-linux-19.0-mlx-amd64.bin force activate reboot 
Action executing ... 
Installing ONIE image 
Action executing ... 
ONIE install completed successfully 
Action succeeded 
```

{{< /tab >}}
{{< tab "ONIE commands ">}}

1. Place the Cumulus Linux image in a directory on your web server.

2. If necessary, assign a static address to eth0. Refer to {{<link url="Quick-Start-Guide/#wired-ethernet-management" text="Wired Ethernet Management">}}.

3. From the Cumulus Linux command prompt, run the `onie-install` command, then reboot the switch.

```
cumulus@switch:~$ sudo onie-install -a -i http://10.0.1.251/path/to/cumulus-install-x86_64.bin
```

{{< /tab >}}
{{< /tabs >}}

{{< /tab >}}
{{< /tabs >}}

## Install Using FTP Without a Web Server

Follow the steps below if your laptop is on the same network as the switch eth0 interface but *no* DHCP server is available.

{{< tabs "TabID197 ">}}
{{< tab "Install from ONIE ">}}

1. [Boot into ONIE install mode](#boot-into-onie-install-mode)

2. Set up DHCP or static addressing for eth0. The following example assigns a static address to eth0:

```
ONIE:/ #ip addr add 10.0.1.252/24 dev eth0
```

3. If you are using static addressing, disable ONIE discovery mode:

```
onie# onie-discovery-stop
```

On older ONIE versions, if the `onie-discovery-stop` command is not supported, run:

```
onie# /etc/init.d/discover.sh stop
```

4. Place the Cumulus Linux image into a TFTP or FTP directory.

5. If you are not using DHCP options, run one of the following commands (tftp for TFTP or ftp for FTP):

```
ONIE# onie-nos-install ftp://local-ftp-server/cumulus-install-x86_64.bin
ONIE# onie-nos-install tftp://local-tftp-server/cumulus-install-[PLATFORM].bin
```

{{< /tab >}}
{{< tab "Install from Cumulus Linux ">}}

{{< tabs "TabID233 ">}}
{{< tab "NVUE Commands ">}}

1. Place the Cumulus Linux image into an FTP directory (TFTP is *not* supported in  Cumulus Linux).

2. From the Cumulus Linux command prompt, run the `nv action install system image onie ftp://<image> force activate reboot` command. This command installs the Cumulus Linux image without prompts and reboots the switch.

```
cumulus@switch:~$ nv action install system image onie ftp://local-ftp-server/cumulus-install-x86_64.bin force activate reboot
```

{{< /tab >}}
{{< tab "ONIE commands ">}}

1. Place the Cumulus Linux image into an FTP directory (TFTP is *not* supported in  Cumulus Linux).

2. From the Cumulus Linux command prompt, run the following command, then reboot the switch.

```
cumulus@switch:~$ sudo onie-install -a -i ftp://local-ftp-server/cumulus-install-x86_64.bin
```

{{< /tab >}}
{{< /tabs >}}

{{< /tab >}}
{{< /tabs >}}

## Install Using a Local File

Follow the steps below to install the Cumulus Linux image referencing a local file.

{{< tabs "TabID217 ">}}
{{< tab "Install from ONIE ">}}

1. [Boot into ONIE install mode](#boot-into-onie-install-mode)

2. Set up DHCP or static addressing for eth0. The following example assigns a static address to eth0:

    ```
    ONIE:/ #ip addr add 10.0.1.252/24 dev eth0
    ```

3. If you are using static addressing, disable ONIE discovery mode.

    ```
    onie# onie-discovery-stop
    ```

    On older ONIE versions, if the `onie-discovery-stop` command is not supported, run:

    ```
    onie# /etc/init.d/discover.sh stop
    ```

4. Use scp to copy the Cumulus Linux image to the switch.

5. Run the installer manually from ONIE:

    ```
    ONIE:/ #onie-nos-install /path/to/local/file/cumulus-install-x86_64.bin
    ```

{{< /tab >}}
{{< tab "Install from Cumulus Linux ">}}

You can stage a Cumulus Linux image and other files, such as a ZTP script or an NVUE `startup.yaml` file, then run the installation on the switch when you are ready.

You can provide the following file paths:
- The local file path (absolute or relative path)
- `http://server/path/`
- `https://server/path/`
- `scp://user@server/path/`
- `ftp://server/path/` (anonymous only)

{{< tabs "TabID287 ">}}
{{< tab "NVUE Commands ">}}

The following example stages an image on an HTTP server:

```
cumulus@cumulus:~$ nv action install system image onie http://203.0.113.10/image-installer
```

The following example stages an image and a ZTP script on an HTTP server:

```
cumulus@cumulus:~$ nv action install system image onie http://203.0.113.10/image-installer ztp http://203.0.113.10/ztp-script
```

The following example stages an image on an HTTP server and a local NVUE `startup.yaml` file:

```
cumulus@cumulus:~$ nv action install system image onie http://203.0.113.10/image-installer startup-config /etc/nvue.d/startup.yaml
``` 

You can combine the options. For example to stage an image on an HTTP server, a local NVUE `startup.yaml` file, and a ZTP script, run the `nv action install system image onie http://203.0.113.10/image-installer ztp http://203.0.113.10/ztp-script startup-config /etc/nvue.d/startup.yaml` command.

To activate the staged installation and reboot the switch, add the `activate reboot` commands; for example, `nv action install system image onie http://203.0.113.10/image-installer startup-config /etc/nvue.d/startup.yaml activate reboot`.

To suppress the prompts and allow the action to proceed non-interactively, use the `force` option. NVIDIA recommends using the `force` option for scripted, automated, or REST API invocations; for example, `nv action install system image onie http://203.0.113.10/image-installer startup-config /etc/nvue.d/startup.yaml force activate reboot`.

{{< /tab >}}
{{< tab "ONIE commands ">}}

Use these options to stage additional files with the Cumulus Linux image:
- `-z` stages a <span class="a-tooltip">[ZTP](## "Zero Touch Provisioning")</span> script.
- `-t` stages an NVUE `startup.yaml` file.

The following example stages an image on an HTTP server:

```
cumulus@cumulus:~$ sudo onie-install -i http://203.0.113.10/image-installer 
```

The following example stages an image and a ZTP script on an HTTP server:

```
cumulus@cumulus:~$ sudo onie-install -i http://203.0.113.10/image-installer -z http://203.0.113.10/ztp-script
```

The following example stages an image on an HTTP server and a local NVUE `startup.yaml` file:

```
cumulus@cumulus:~$ sudo onie-install -i http://203.0.113.10/image-installer -t /etc/nvue.d/startup.yaml
```

Use the `-z` option to specify an existing ZTP script that takes no action. For example, create a file called `/tmp/cumulus_ztp.sh` that contains the line `#!/bin/bash # CUMULUS-AUTOPROVISIONING` and specify `sudo onie-install -fa -i <image-path> -z /tmp/cumulus_ztp.sh -t /etc/nvue.d/startup.yaml`.

To activate the staged installation, use the `-a` option, then reboot the switch:

```
cumulus@cumulus:~$ sudo onie-install -a
WARNING: This will wipe out all system data
WARNING: Make sure to back up your data
Are you sure (N/y)? y
Activating staged installer...done.
Reboot required to take effect.
```

You can combine the `-i`, `-z`, `-t` and `-a` options. In addition, you can use the `-f` (force) option together with the `-a` option to suppress the yes and no prompts:

```
cumulus@cumulus:~$ sudo onie-install -fa -i http://203.0.113.10/image-installer -z http://203.0.113.10/ztp-script -t /etc/nvue.d/startup.yaml
Staging installer image... Adding ZTP script...done.
Activating staged installer...done.
Reboot required to take effect.
```

{{< /tab >}}
{{< /tabs >}}

{{< /tab >}}
{{< /tabs >}}

{{%notice note%}}
If your NVUE `startup.yaml` file includes certificate configuration for gNMI, the NVUE API, or other features, NVUE does not restore the certificate files. Manually back up and restore your certificate files to the same path after the ONIE image upgrade is complete.
{{%/notice%}}

{{%notice note%}}
When you stage an NVUE `startup.yaml` file, ZTP still runs after the new image installs. To prevent ZTP from running after the new image installs, either:
- Run the `nv action disable system ztp` or `sudo ztp -d` command to disable ZTP after the new image is running.
{{%/notice%}}


## Install Using a USB Drive

Follow the steps below to install the Cumulus Linux image using a USB drive.

{{%notice tip%}}
Installing Cumulus Linux using a USB drive is not scalable. DHCP can scale to hundreds of switch installs with zero manual input unlike USB installs.
{{%/notice%}}

### Prepare for USB Installation

1. From the {{<exlink url="https://enterprise-support.nvidia.com/s/downloads" text="NVIDIA Enterprise support portal">}}, download the appropriate Cumulus Linux image for your platform.
2.  From a computer, prepare your USB drive by formatting it using one of the supported formats: FAT32, vFAT or EXT2.

    {{< expand "Optional: Prepare a USB Drive inside Cumulus Linux"  >}}

a. Insert your USB drive into the USB port on the switch running Cumulus Linux and log in to the switch. Examine output from `cat /proc/partitions` and `sudo fdisk -l [device]` to determine the location of your USB drive. For example, `sudo fdisk -l /dev/sdb`.

   These instructions assume your USB drive is the `/dev/sdb` device, which is typical if you insert the USB drive after the machine is already booted. However, if you insert the USB drive during the boot process, it is possible that your USB drive is the `/dev/sda` device. Make sure to modify the commands below to use the proper device for your USB drive.

b. Create a new partition table on the USB drive. If the `parted` utility is not on the system, install it with `sudo -E apt-get install parted`.

   ```
   sudo parted /dev/sdb mklabel msdos
   ```

c. Create a new partition on the USB drive:

   ```
   sudo parted /dev/sdb -a optimal mkpart primary 0% 100%
   ```

d. Format the partition to your filesystem of choice using *one* of the examples below:

   ```
   sudo mkfs.ext2 /dev/sdb1
   sudo mkfs.msdos -F 32 /dev/sdb1
   sudo mkfs.vfat /dev/sdb1
   ```

   To use `mkfs.msdos` or `mkfs.vfat`, you need to install the `dosfstools` package from the
{{<link url="Adding-and-Updating-Packages" text="Debian software repositories">}}, as they are not included by default.

e. To continue installing Cumulus Linux, mount the USB drive to move files:

   ```
   sudo mkdir /mnt/usb
   sudo mount /dev/sdb1 /mnt/usb
   ```

{{< /expand >}}

3. Copy the Cumulus Linux image to the USB drive, then rename the image file to `onie-installer-x86_64`.

    You can also use any of the {{<exlink url="http://opencomputeproject.github.io/onie/design-spec/discovery.html#default-file-name-search-order" text="ONIE naming schemes mentioned here">}}.

    When using a MAC or Windows computer to rename the installation file, the file extension can still be present. Make sure you remove the file extension so that ONIE can detect the file.

4. Insert the USB drive into the switch, then prepare the switch for installation:

    - If the switch is offline, connect to the console and power on the switch.
    - If the switch is already online in ONIE, use the `reboot` command.

    SSH sessions to the switch get dropped after this step. To complete the remaining instructions, connect to the console of the switch. Cumulus Linux switches display their boot process to the console; you need to monitor the console specifically to complete the next step.

5. [Boot into ONIE install mode](#boot-into-onie-install-mode)

6. The switch recognizes the USB drive and mounts it automatically. Cumulus Linux installation begins.

7. After installation completes, the switch automatically reboots into the newly installed instance of Cumulus Linux.

## ONIE Installation Options

You can run several installer command line options from ONIE to perform basic switch configuration automatically after installation completes and Cumulus Linux boots for the first time. These options enable you to:

- Set a unique password for the *cumulus* user
- Provide an initial network configuration
- Execute a ZTP script to perform necessary configuration

{{%notice note%}}
The `onie-nos-install` command does *not* allow you to specify command line parameters. You must access the switch from the console and transfer a disk image to the switch. You must then make the disk image executable and install the image directly from the ONIE command line with the options you want to use.

The following example commands transfer a disk image to the switch, make the image executable, and install the image with the `--password` option to change the default cumulus user password:

```
ONIE:/ # wget http://myserver.datacenter.com/cumulus-linux-4.4.0-mlx-amd64.bin
ONIE:/ # chmod 755 cumulus-linux-4.4.0-mlx-amd64.bin
ONIE:/ # ./cumulus-linux-4.4.0-mlx-amd64.bin --password 'MyP4$$word'
```
{{%/notice%}}

You can run more than one option in the same command.

### Boot Into ONIE Install Mode

To boot the switch into ONIE install mode, connect a console cable to the switch and monitor the console. When you see the five-second countdown, press esc or F4 to go to the GRUB menu, then use the arrow keys to select the ONIE option from the first GRUB screen. (If you press esc or F4 more than one time, the GRUB CLI opens. Type `normal`, then press Enter to go back to the countdown timer.)

   {{%notice info%}}
**Before** the GRUB menu appears, the switch goes through the boot cycle. Do **not** interrupt this autoboot process when you see the following lines; wait until you see the GRUB menu.

```
...
USB0:  Bringing USB2 host out of reset...
Net:   eth-0
SF:    MX25L6405D with page size 4 KiB, total 8 MiB
Hit any key to stop autoboot:  2
```
{{%/notice%}}

{{< img src = "/images/cumulus-linux/install-image-GNUx86-1.png" >}}

Cumulus Linux on x86 uses GRUB chainloading to present a second GRUB menu specific to the ONIE partition. No action is necessary in this menu to select the default option *ONIE: Install OS*.

{{< img src = "/images/cumulus-linux/install-image-GNUx86-2.png" >}}

### Set the cumulus User Password

The default *cumulus* user account password is `cumulus`. When you log into Cumulus Linux for the first time, you must provide a new password for the *cumulus* account, then log back into the system.

To automate this process, you can specify a new password from the command line of the installer with the `--password '<clear text-password>'` option. For example, to change the default *cumulus* user password to `MyP4$$word`:

```
ONIE:/ # ./cumulus-linux-4.4.0-mlx-amd64.bin --password 'MyP4$$word'
```

To provide a hashed password instead of a clear text password, use the `--hashed-password '<hash>'` option. An encrypted hash maintains a secure management network.

1. Generate a sha-512 password hash with the following `openssl` command. The example command generates a sha-512 password hash for the password `MyP4$$word`.

   ```
   user@host:~$ openssl passwd -6 'MyP4$$word'
   6$LXOrvmOkqidBGqu7$dy0dpYYllekNKOY/9LLrobWA4iGwL4zHsgG97qFQWAMZ3ZzMeyz11JcqtgwKDEgYR6RtjfDtdPCeuj8eNzLnS.
   ```

2. Specify the new password from the command line of the installer with the `--hashed-password '<hash>'` command:

   ```
   ONIE:/ # ./cumulus-linux-4.4.0-mlx-amd64.bin  --hashed-password '6$LXOrvmOkqidBGqu7$dy0dpYYllekNKOY/9LLrobWA4iGwL4zHsgG97qFQWAMZ3ZzMeyz11JcqtgwKDEgYR6RtjfDtdPCeuj8eNzLnS.'
   ```

{{%notice note%}}
If you specify both the `--password` and `--hashed-password` options, the `--hashed-password` option takes precedence and the switch ignores the `--password` option.
{{%/notice%}}

### Provide Initial Network Configuration

To provide initial network configuration automatically when Cumulus Linux boots for the first time after installation, use the `--interfaces-file <filename>` option. For example, to copy the contents of a file called `network.intf` into the `/etc/network/interfaces` file and run the `ifreload -a` command:

```
ONIE:/ # ./cumulus-linux-4.4.0-mlx-amd64.bin  --interfaces-file network.intf
```

### Execute a ZTP Script

To run a ZTP script that contains commands to execute after Cumulus Linux boots for the first time after installation, use the `--ztp <filename>` option. For example, to run a ZTP script called `initial-conf.ztp`:

```
ONIE:/ # ./cumulus-linux-4.4.0-mlx-amd64.bin --ztp initial-conf.ztp
```

The ZTP script must contain the `CUMULUS-AUTOPROVISIONING` string near the beginning of the file and must reside on the ONIE filesystem. Refer to {{<link url="Zero-Touch-Provisioning-ZTP" text="Zero Touch Provisioning - ZTP">}}.

If you use the `--ztp` option together with any of the other command line options, the ZTP script takes precedence and the switch ignores other command line options.

## Change the Default BIOS Password

To provide a layer of security and to prevent unauthorized access to the switch, NVIDIA recommends you change the default BIOS password. The default BIOS password is `admin`.

To change the default BIOS password:

1. During system boot, press `Ctrl+B` through the serial console while the BIOS version prints.

    {{< img src = "/images/cumulus-linux/SB-BIOS-post.png" >}}

2. From the **Security** menu, select **Administrator Password**.

  {{< img src = "/images/cumulus-linux/SB-BIOS-sec-passwd.png" >}}

3. Follow the prompts.

## Edit the Cumulus Linux Image (Advanced)

The Cumulus Linux disk image file contains a BASH script that includes a set of variables. You can set these variables to be able to install a fully configured system with a single image file.

{{< expand "To edit the image"  >}}

### Example Image File

The Cumulus Linux disk image file is a self-extracting executable. The executable part of the file is a BASH script at the beginning of the file. Towards the beginning of this BASH script are a set of variables with empty strings:

```
...
CL_INSTALLER_PASSWORD=''
CL_INSTALLER_HASHED_PASSWORD=''
CL_INSTALLER_LICENSE=''
CL_INSTALLER_INTERFACES_FILENAME=''
CL_INSTALLER_INTERFACES_CONTENT=''
CL_INSTALLER_ZTP_FILENAME=''
CL_INSTALLER_QUIET=""
CL_INSTALLER_FORCEINST=""
CL_INSTALLER_INTERACTIVE=""
CL_INSTALLER_EXTRACTDIR=""
CL_INSTALLER_PAYLOAD_SHA256="72a8c3da28cda7a610e272b67fa1b3a54c50248bf6abf720f73ff3d10e79ae76"
```

You can set these variables:

| Variable | Description |
| -------- | ----------- |
| `CL_INSTALLER_PASSWORD` |Defines the clear text password.<br>This variable is equivalent to the ONIE installer command line option `--password`.  |
| `CL_INSTALLER_HASHED_PASSWORD` | Defines the hashed password.<br>This variable is equivalent to the ONIE installer command line option `--hashed-password`.<br>If you set both the `CL_INSTALLER_PASSWORD` and `CL_INSTALLER_HASHED_PASSWORD` variable, the `CL_INSTALLER_HASHED_PASSWORD` takes precedence. |
| `CL_INSTALLER_INTERFACES_FILENAME` | Defines the name of the file on the ONIE filesystem you want to use as the `/etc/network/interfaces` file. <br>This variable is equivalent to the ONIE installer command line option `--interfaces-file`.|
| `CL_INSTALLER_INTERFACES_CONTENT` | Describes the network interfaces available on your system and how to activate them. Setting this variable defines the contents of the `/etc/network/interfaces` file.<br>There is no equivalent ONIE installer command line option.<br>If you set both the `CL_INSTALLER_INTERFACES_FILENAME` and `CL_INSTALLER_INTERFACES_CONTENT` variables, the `CL_INSTALLER_INTERFACES_FILENAME` takes precedence. |
| `CL_INSTALLER_ZTP_FILENAME` | Defines the name of the ZTP file on the ONIE filesystem you want to execute at first boot after installation. <br>This variable is equivalent to the ONIE installer command line option `--ztp`|

### Edit the Image File

Because the Cumulus Linux image file is a binary file, you cannot use standard text editors to edit the file directly. Instead, you must split the file into two parts, edit the first part, then put the two parts back together.

1. Copy the first 20 lines to an empty file:

```
head -20 cumulus-linux-4.4.0-mlx-amd64.bin > cumulus-linux-4.4.0-mlx-amd64.bin.1
```

2. Remove the first 20 lines of the image, then copy the remaining lines into another empty file:

```
sed -e '1,20d' cumulus-linux-4.4.0-mlx-amd64.bin > cumulus-linux-4.4.0-mlx-amd64.bin.2
```

The original file is now split, with the first 20 lines in `cumulus-linux-4.4.0-mlx-amd64.bin.1` and the remaining lines in `cumulus-linux-4.4.0-mlx-amd64.bin.2`.

3. Use a text editor to change the variables in `cumulus-linux-4.4.0-mlx-amd64.bin.1`.

4. Put the two pieces back together using `cat`:

```
cat cumulus-linux-4.4.0-mlx-amd64.bin.1 cumulus-linux-4.4.0-mlx-amd64.bin.2 > cumulus-linux-4.4.0-mlx-amd64.bin.final
```
5. Calculate the new checksum and update the `CL_INSTALLER_PAYLOAD_SHA256` variable.  
`sed -e '1,/^exit_marker$/d' "cumulus-linux-4.4.0-mlx-amd64.bin.final" | sha256sum | awk '{ print $1 }'`

This following example shows a modified image file:

```
...
CL_INSTALLER_PAYLOAD_SHA256='d14a028c2a3a2bc9476102bb288234c415a2b01f828ea62ac332e42f'
CL_INSTALLER_PASSWORD='MyP4$$word'
CL_INSTALLER_HASHED_PASSWORD=''
CL_INSTALLER_LICENSE='customer@datacenter.com|4C3YMCACDiK0D/EnrxlXpj71FBBNAg4Yrq+brza4ZtJFCInvalid'
CL_INSTALLER_INTERFACES_FILENAME=''
CL_INSTALLER_INTERFACES_CONTENT='# This file describes the network interfaces available on your system and how to activate them.

source /etc/network/interfaces.d/*.intf

# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interface
auto eth0
iface eth0 inet dhcp
	vrf mgmt

auto bridge
iface bridge
    bridge-ports swp1 swp2
    bridge-pvid 1
    bridge-vids 10 11
    bridge-vlan-aware yes

auto mgmt
iface mgmt
	address 127.0.0.1/8
	address ::1/128
	vrf-table auto
'
CL_INSTALLER_ZTP_FILENAME=''
...
```

You can install this edited image file in the usual way, by using the ONIE install waterfall or the `onie-nos-install` command.

If you install the modified installation image and specify installer command line parameters, the command line parameters take precedence over the variables modified in the image.

{{< /expand >}}

## Secure Boot

Secure Boot validates each binary image loaded during system boot with key signatures that correspond to a stored trusted key in firmware.

{{%notice note%}}
Secure Boot is only on the NVIDIA SN3700C-S switch and switches with the Spectrum-4 ASIC.
{{%/notice%}}
<!-- vale off -->
Secure Boot settings are in the BIOS Security menu. To access BIOS, press `Ctrl+B` through the serial console during system boot while the BIOS version prints:
<!-- vale on -->
    {{< img src = "/images/cumulus-linux/SB-BIOS-post.png" >}}

To access the BIOS menu, use `admin` which is the default BIOS password:

    {{< img src = "/images/cumulus-linux/SB-BIOS-main.png" >}}

NVIDIA recommends changing the default BIOS password; navigate to **Security** and select **Administrator Password**.

To validate or change the Secure Boot mode, navigate to **Security** and select **Secure Boot**:

    {{< img src = "/images/cumulus-linux/SB-BIOS-secboot.png" >}}

In the Secure Boot menu, you can enable and disable Secure Boot mode. To install an unsigned version of Cumulus Linux or access ONIE without a prompt for a username and password, set Secure Boot to `disabled`:

    {{< img src = "/images/cumulus-linux/SB-BIOS-secbootEnableDisable.png" >}}

To access ONIE when Secure Boot is `enabled`, authentication is necessary. The default username and password are both `root`:

```
ONIE: Rescue Mode ...
Platform  : x86_64-mlnx_x86-r0
Version   : 2021.02-5.3.0006-rc3-115200
Build Date: 2021-05-20T14:27+03:00
Info: Mounting kernel filesystems... done.

Info: Mounting ONIE-BOOT on /mnt/onie-boot ...
[   17.011057] ext4 filesystem being mounted at /mnt/onie-boot supports timestamps until 2038 (0x7fffffff)
Info: Mounting EFI System on /boot/efi ...
Info: BIOS mode: UEFI
Info: Using eth0 MAC address: b8:ce:f6:3c:62:06
Info: eth0:  Checking link... up.
Info: Trying DHCPv4 on interface: eth0
ONIE: Using DHCPv4 addr: eth0: 10.20.84.226 / 255.255.255.0
Starting: klogd... done.
Starting: dropbear ssh daemon... done.
Starting: telnetd... done.
discover: Rescue mode detected.  Installer disabled.

Please press Enter to activate this console. To check the install status inspect /var/log/onie.log.
Try this:  tail -f /var/log/onie.log

** Rescue Mode Enabled **
login: root
Password: root
ONIE:~ #
```

To validate the Secure Boot status of a system from Cumulus Linux, run the `mokutil --sb-state` command.
```
cumulus@leaf01:mgmt:~$ mokutil --sb-state
SecureBoot enabled
```

{{%notice note%}}
On a switch with the Spectrum-4 ASIC, if the ASIC firmware fails to boot, you see a message alerting you to contact NVIDIA Customer Support for further options.
{{%/notice%}}

### Show Secure Boot Details

To show secure boot details, you can run NVUE commands or the Linux `mokutil` command.

{{< tabs "TabID659 ">}}
{{< tab "NVUE Commands ">}}

To show the system boot security state (`enabled`, `disabled`, or `not-supported`), run the `nv show system` command.

```
cumulus@switch:~$ nv show system
                   operational          applied                
-----------------  -------------------  -----------------
uptime             5:07:49                                                  
hostname           leaf01               leaf01          
fqdn               leaf01                                                   
product-name       Cumulus Linux                                            
security                                                                    
  secure-boot                                                               
    state          not-supported                                            
dns                                                                         
  domain                                                                    
date-time                                                                   
  local-time       2026-04-15 21:23:16                                      
  timezone         Etc/UTC              Etc/UTC                                                        
...    
```

To show secure boot details, run the `nv show system security secure-boot` command. The output shows the Secure Boot Key Database (DB) and SBAT revocation values in a consolidated view so that you can review enrolled keys with certificate details, monitor validity status, and view SBAT revocation information.

Certificate details include:
- SHA1 fingerprint
- Signature algorithm
- Validity status (generated-on and expiring-on dates)
- Issuer attributes (indexed and structured)

SBAT revocation information includes:
- Component name
- Version number
- Generation date (in YYYY-MM-DD format)
- Revision ID

```
cumulus@switch:~$ nv show system security secure-boot
key-database
===============
No Data

sbat-revocation
==================
No Data
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

To show the secure boot state, run the `mokutil --sb-state` command:

```
cumulus@switch:~$ mokutil --sb-state
```

To show Secure Boot Key Database (DB) details, run the `mokutil --db` command:

```
cumulus@switch:~$ mokutil --db 
```

To show SBAT revocation details, run the `mokutil --list-sbat-revocations` command:

```
cumulus@switch:~$ mokutil --list-sbat-revocations
```

{{< /tab >}}
{{< /tabs >}}

### Downgrade a Secure Boot Switch

The SN3700C-S, SN5400, and SN5600 secure boot switch running Cumulus Linux boots with shim 15.8 that adds entries to the SBAT revocations to prevent the switch from booting shim 15.7 or earlier (in Cumulus Linux 5.10 or Cumulus Linux 5.9.2 and earlier), which has security vulnerabilities.

After downgrading the switch from Cumulus Linux 5.20.0 with ONIE, follow the steps below to disable, then enable secure boot **before** the switch boots.

You can also follow the steps below to recover a downgraded secure boot switch that does not boot and that shows the following error:

  ```
  Verifiying shim SBAT data failed: Security Policy Violation
  Something has gone seriously wrong: SBAT self-check failed: Security Policy Violation
  ```

1. On the switch, **disable** SecureBoot in BIOS:

   a. Press Ctrl B through the serial console during system boot while the BIOS version prints.

   b. When prompted, provide the BIOS password. The default password is `admin`.

   c. To disable secure boot, navigate to `Security`, and change `Secure Boot` to `Disabled`.

   d. Select `Save & Exit`.

2. Boot into Cumulus Linux.

3. Run the `mokutil --set-sbat-policy delete` command.

4. Reboot the switch.

5. Follow steps a through d above to **enable** secure boot in BIOS. In step c, change `Secure Boot` to `Enabled`.

## Read-Only Image and Layered Root Filesystem

<!-- REVIEW: Drafted from the new installer functional spec (rev 1.0, 5.20). The spec says there is no in-place path from 5.19 or earlier to 5.20 (only an ONIE install), and that cl-image-upgrade refuses on the new layout. Whats-New/_index.md and Upgrading-Cumulus-Linux.md still say you can reach 5.20 with optimized image upgrade from 5.17 and 5.18. Confirm with engineering which is correct and fix the other pages. The spec also gives no quality label (Beta or GA) and no platform list. Delete this comment before publishing. -->

Cumulus Linux 5.20 installs the root filesystem as a single read-only image and assembles the root filesystem from layers at every boot. The install no longer uses an intermediate installer operating system, so it takes two reboots instead of four.

The disk holds two image volumes (slots) and one writable volume. The install writes the image to the first slot and copies it to the second slot. Until A/B upgrade is available on the new layout, the second slot is otherwise unused.

The root filesystem (`/`) combines three layers. A file is read from the topmost layer that contains it:

| Layer | Content | Location |
| ----- | ------- | -------- |
| Writable layer | Everything written after the install, such as configuration, replaced binaries, and installed packages. | `/` |
| Platform layer | Settings that depend on the switch model and the disk, generated at install time. | `/.cl-platform-layer` |
| Image | The Cumulus Linux root filesystem as built. Read-only. | `/.cl-base-image` |

The `/var` directory is a second overlay shared by both slots, and `/boot` is a directory on the writable volume. The `/`, `/var`, and `/boot` directories share one filesystem, so a full `/var` is a full `/`.

The install command and options are the same as in earlier releases:

```
cumulus@switch:~$ sudo onie-install -a -i <image-url-or-path> [-t <startup.yaml>] [-z <ztp-script>]
cumulus@switch:~$ sudo reboot
```

The `-t` option carries the NVUE startup configuration file and the `-z` option carries a ZTP script. The `-a` option activates the install at the next reboot.

NVUE has no new commands for the layout. Use the following Linux commands to inspect it:

| Command | Description |
| ------- | ----------- |
| `findmnt /` | Shows the overlay mount for the root filesystem. |
| `findmnt /.cl-base-image` | Shows the image mount (`erofs`) and its slot volume. |
| `sudo lvs cumulus` | Shows the volumes `cl-base-1`, `cl-base-2`, and `cl-overlay`. |
| `df -h / /.cl-base-image /var /boot` | Shows disk use. The image shows 100 percent used because it is read-only and sized to its content. |
| `grep -o 'cl_base=[0-9]' /proc/cmdline` | Shows the running slot. |

### Restore a Shipped File

If you replace a file that the image provides, such as a binary, the replacement lands on the writable layer and persists across reboots. To go back to the shipped file, copy it from the image:

```
cumulus@switch:~$ sudo cp /.cl-base-image/usr/lib/frr/zebra /usr/lib/frr/zebra
```

Deleting the replacement file does not restore the shipped file because the deletion hides it. A {{<link url="Factory-Reset" text="complete factory reset">}} empties the writable layer and returns the switch to its state after the install.

### Install Logs

Every install leaves a timing record and logs. The `/var/log/cumulus/install-timing.json` file shows the duration of each stage of the last install. The `overlay-root.log` file at the top of the writable volume records every boot and install phase, and survives every factory reset mode. `cl-support` collects these files. Refer to {{<link url="Understanding-the-cl-support-Output-File" text="Understanding the cl-support Output File">}}.

{{%notice warning%}}
- There is no in-place upgrade path from Cumulus Linux 5.19 or earlier to 5.20 because the disk layout changes. The ONIE install is the only way to upgrade across the layout change.
- Until A/B upgrade is available on the new layout, every version change on a 5.20 switch is an ONIE install, and `cl-image-upgrade` refuses to run with a message that points to `onie-install`.
- The first boot after an install updates the ASIC firmware unconditionally. The management interface and SSH are not available until the update completes.
- Cumulus Linux stores a startup configuration that you pass with `onie-install -t` in the platform layer. A complete factory reset keeps the platform layer, so that configuration returns after the reset. Reinstall without `-t` to drop it.
- To go back to Cumulus Linux 5.19, run `onie-install` with a 5.19 image. The 5.19 installer restores the 5.19 disk layout.
{{%/notice%}}

## Considerations

If you run `onie-install` without the `-t` option and the `nv config patch <config>` or `nv config replace <config>` command fails, try to translate the configuration file with the `nv config translate <config.yaml> > <translated-config.yaml>` command before you run `onie-install`.
## Related Information

- {{<exlink url="https://enterprise-support.nvidia.com/s/article/NVIDIA-Enterprise-Support-Guide-for-New-Users#NVIDIA-Enterprise-Support-Portal" text="NVIDIA Enterprise Support Portal User Guide">}}
- {{<exlink url="http://opencomputeproject.github.io/onie/design-spec/" text="ONIE Design Specification">}}
- {{<exlink url="https://enterprise-support.nvidia.com/s/downloads" text="NVIDIA Enterprise support portal">}}
- {{<link url="Managing-Cumulus-Linux-Disk-Images-with-ONIE" text="Managing Cumulus Linux Disk Images with ONIE">}}
