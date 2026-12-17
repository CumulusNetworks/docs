---
title: TACACS
author: NVIDIA
weight: 180
toc: 4
---
Cumulus Linux implements TACACS+ client <span class="a-tooltip">[AAA](## "Accounting, Authentication, and Authorization")</span> in a transparent way with minimal configuration. The client implements the TACACS+ protocol as described in {{<exlink url="https://tools.ietf.org/html/draft-grant-tacacs-02" text="this IETF document">}}. There is no need to create accounts or directories on the switch. Accounting records go to all configured TACACS+ servers by default. Using per-command authorization requires additional setup on the switch.

TACACS+ in Cumulus Linux:
- Uses PAM authentication and includes `login`, `ssh`, `sudo` and `su`.
- Allows users with privilege level 15 to run any command with sudo.
- Allows users with privilege level 15 to run NVUE `nv set`, `nv unset`, and `nv apply` commands in addition to `nv show` commands. TACACS+ users with a lower privilege level can only execute `nv show` commands.
- Supports up to eight TACACS+ servers. Be sure to configure your TACACS+ servers in addition to the TACACS+ client. Refer to your TACACS+ server documentation.

## TACACS+ Client Packages

{{%notice warningnopad%}}
If your switch is not running the latest release of Cumulus Linux, you must configure `apt` preferences to avoid installing TACACS+ packages from a release that does not match the current version:

```
cumulus@switch:~$ sudo nano /etc/apt/preferences.d/10_prefer_cumulus_local_apt_archive
```

Place the following content into the file and save it:

```
Package: *
Pin: release a=cumulus-local-apt-archive
Pin-Priority: 992
```

Then run `sudo apt-get update` before proceeding with the following steps.
{{%/notice%}}


{{< tabs "TabID36 ">}}
{{< tab "NVUE Commands ">}}
NVUE automatically installs the TACACS+ packages; you do **not** have to manually install the packages with `apt-get` if you use NVUE commands to configure TACACS+.
{{< /tab >}}

{{< tab "Linux Commands ">}}
If you use Linux commands to configure TACACS+, you must install the TACACS+ packages. You can install the TACACS+ packages even if the switch is not connected to the internet; the packages are in the `cumulus-local-apt-archive` repository in the {{<link url="Adding-and-Updating-Packages#add-a-package" text="Cumulus Linux image">}}.

To install all required packages, run these commands:

```
cumulus@switch:~$ sudo -E apt-get update
cumulus@switch:~$ sudo -E apt-get install tacplus-client
```
{{< /tab >}}
{{< /tabs >}}

## Required TACACS+ Client Configuration

Configure the following required settings on the switch (the TACACS+ client).
- Set the IP address or hostname of at least one TACACS+ server.
- Set the secret (key) shared between the TACACS+ server and client.
- Set the VRF you want to use to communicate with the TACACS+ server. This is typically the management VRF (`mgmt`), which is the default VRF on the switch. To reach different TACACS+ servers through different VRFs, refer to {{<link url="#configure-tacacs-servers-in-different-vrfs" text="Configure TACACS+ Servers in Different VRFs">}}.

If you use NVUE commands to configure TACACS+, you must also set the priority for the authentication order for local and TACACS+ users.

{{< tabs "TabID31 ">}}
{{< tab "NVUE Commands ">}}

NVUE commands require you to specify the priority for each TACACS+ server. You must set a priority even if you only specify one server.

The following example commands set:
- The TACACS+ server priority to 5.
- The IP address of the server to 192.168.0.30.
- The secret to abcdefghijklmnopqrstuvwxyz.
  {{%notice note%}}
  If you include special characters in the password (such as $), you must enclose the password in single quotes (').
  {{%/notice%}}
- The VRF to `mgmt`.
- The authentication order so that TACACS+ authentication has priority over local.

```
cumulus@switch:~$ nv set system aaa tacacs server 192.168.0.30 priority 5
cumulus@switch:~$ nv set system aaa tacacs server 192.168.0.30 secret abcdefghijklmnopqrstuvwxyz
cumulus@switch:~$ nv set system aaa tacacs vrf mgmt 
cumulus@switch:~$ nv set system aaa authentication order tacacs local
cumulus@switch:~$ nv config apply
```

If you want the server to use IPv6, you must add the `nv set system aaa tacacs server <server-id> prefer-ip-version 6` command:

```
cumulus@switch:~$ nv set system aaa tacacs server SERVER1 priority 5
cumulus@switch:~$ nv set system aaa tacacs server SERVER1 prefer-ip-version 6
...
```

If you configure more than one TACACS+ server, you need to set the priority for each server. If the switch cannot establish a connection with the server that has the highest priority, it tries to establish a connection with the next highest priority server. The server with the lower number has the higher priority. In the example below, server 192.168.0.30 with a priority value of 5 has a higher priority than server 192.168.1.30, which has a priority value of 10.

```
cumulus@switch:~$ nv set system aaa tacacs server 192.168.0.30 priority 5
cumulus@switch:~$ nv set system aaa tacacs server 192.168.0.30 secret abcdefghijklmnopqrstuvwxyz 
cumulus@switch:~$ nv set system aaa tacacs server 192.168.1.30 priority 10
cumulus@switch:~$ nv set system aaa tacacs server 192.168.0.30 secret zyxwvutsrqponmlkjihgfedcba
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

1. Edit the `/etc/tacplus_servers` file to add at least one server and one shared secret (key). You can specify the server and secret parameters in any order anywhere in the file. Whitespace (spaces or tabs) are not allowed. For example, if your TACACS+ server IP address is `192.168.0.30` and your shared secret is `tacacskey`, add these parameters to the `/etc/tacplus_servers` file:

   ```
   cumulus@switch:~$ sudo nano /etc/tacplus_servers
   secret=abcdefghijklmnopqrstuvwxyz
   server=192.168.0.30
   ```

   Cumulus Linux supports a maximum of eight TACACS+ servers. To specify multiple servers, add one on each line to the `/etc/tacplus_servers` file. Connections establish in the order in the file.

   ```
   cumulus@switch:~$ sudo nano /etc/tacplus_servers
   secret=abcdefghijklmnopqrstuvwxyz
   server=192.168.0.30
   secret=zyxwvutsrqponmlkjihgfedcba
   server=192.168.1.30
   ```

   If you want the server to use IPv6, you must add the `prefer_ip_version=6` parameter in the `/etc/tacplus_servers` file:

   ```
   cumulus@switch:~$ sudo nano /etc/tacplus_servers
   secret=mytacac$key
   server=server5
   prefer_ip_version=ipv6 
   secret=abcdefghijklmnopqrstuvwxyzabcde
   server=server6
   prefer_ip_version=ipv6 
   ```

2. Uncomment the `vrf=mgmt` line:

   ```
   # If the management network is in a vrf, set this variable to the vrf name.
   # This would usually be "mgmt"
   # When this variable is set, the connection to the TACACS+ accounting servers
   # will be made through the named vrf.
   vrf=mgmt
   ```

3. Restart `auditd`:

   ```
   cumulus@switch:~$ sudo systemctl restart auditd
   ```

4. Enable TACACS+:

   ```
   cumulus@switch:~$ sudo pam-auth-update --enable tacplus
   ```

{{< /tab >}}
{{< /tabs >}}

## Optional TACACS+ Configuration

You can configure the following optional TACACS+ settings:
- The port to use for communication between the TACACS+ server and client. By default, Cumulus Linux uses IP port 49.
- The TACACS timeout value, which is the number of seconds to wait for a response from the TACACS+ server before trying the next TACACS+ server. You can specify a value between 0 and 60. The default is 5 seconds.
- The source IP address to use when communicating with the TACACS+ server so that the server can identify the client switch. You must specify an IPv4 address, which must be valid for the interface you use. This source IP address is typically the loopback address on the switch.
<!-- vale off -->
- The TACACS+ authentication type. You can specify <span class="a-tooltip">[PAP](## "Password Authentication Protocol")</span> to send clear text between the user and the server, <span class="a-tooltip">[CHAP](## "Challenge Handshake Authentication Protocol")</span> to establish a <span class="a-tooltip">[PPP](## "Point-to-Point Protocol")</span> connection between the user and the server, or login. The default is PAP.
<!-- vale on -->
- The users you do not want to send to the TACACS+ server for authentication; for example, local user accounts that exist on the switch, such as the cumulus user.
- A separate home directory for each TACACS+ user when the TACACS+ user first logs in. By default, the switch uses the home directory in the mapping accounts in `/etc/passwd`. If the home directory does not exist, the `mkhomedir_helper` program creates it. This option does not apply to accounts with restricted shells (users mapped to a TACACS privilege level that has enforced per-command authorization).
  {{%notice note%}}
If a TACACS user exists and has already connected before you enable a separate home directory for that user, the user home directory already exists under `tacacs_template_user`. Therefore, when adding a local user, the user does not have permissions or ownership of the home directory.
{{%/notice%}}

{{< tabs "TabID111 ">}}
{{< tab "NVUE Commands ">}}

The following example commands set the timeout to 10 seconds and the TACACS+ server port to 32:

```
cumulus@switch:~$ nv set system aaa tacacs timeout 10
cumulus@switch:~$ nv set system aaa tacacs server SERVER1 port 32
cumulus@switch:~$ nv config apply
```

The following example commands set the source IP address to 10.10.10.1 and the authentication type to CHAP:

```
cumulus@switch:~$ nv set system aaa tacacs source-ip 10.10.10.1
cumulus@switch:~$ nv set system aaa tacacs authentication mode chap
cumulus@switch:~$ nv config apply
```

The following example commands exclude the user `USER1` from going to the TACACS+ server for authentication and enables Cumulus Linux to create a separate home directory for each TACACS+ user when the TACACS+ user first logs in:

```
cumulus@switch:~$ nv set system aaa tacacs exclude-user USER1
cumulus@switch:~$ nv set system aaa tacacs authentication per-user-homedir on
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

- To set the server port (use the format `server:port`), source IP address, authentication type, and to enable Cumulus Linux to create a separate home directory for each TACACS+ user, edit the `/etc/tacplus_servers` and `/usr/share/pam-configs/tacplus` files. Restart `auditd`, then run `sudo pam-auth-update –enable tacplus`.
- To set the timeout and the usernames to exclude from TACACS+ authentication, edit the `/etc/tacplus_nss.conf` file (you do not need to restart `auditd`).
- Installing TACACS libraries modifies configuration files to allow TACACS authorization. If you see that TACACS library installation does not modify the configuration files, verify that:
  - The `/usr/share/pam-configs/tacplus` file includes the correct `Priority` and `Auth` settings before calling `pam-auth-update`:

  ```
  Default: yes
  Priority: 514
  Auth-Type: Primary
  Auth:
     [default=ignore success=1] pam_succeed_if.so uid <= 1000 quiet
     [authinfo_unavail=ignore success=end auth_err=ignore user_unknown=ignore default=ignore]    pam_tacplus.so
  ```

  - The `/etc/nsswitch.conf` file includes `tacplus` in the `group` and `passwd` settings:

  ```
  passwd:         tacplus files
  group:          tacplus files
  ```

The following example sets the server port to 32, the authentication type to CHAP, the source IP address to 10.10.10.1, and enables Cumulus Linux to create a separate home directory for each TACACS+ user when the TACACS+ user first logs in:

```
cumulus@switch:~$ sudo nano /etc/tacplus_servers
...
secret=mytacac$key
server=192.168.0.30:32
...
# Sets the IPv4 address used as the source IP address when communicating with
# the TACACS+ server.  IPv6 addresses are not supported, nor are hostnames.
# The address must work when passsed to the bind() system call, that is, it must
# be valid for the interface being used.
source_ip=10.10.10.1
...
# If user_homedir=1, then tacacs users will be set to have a home directory
# based on their login name, rather than the mapped tacacsN home directory.
# mkhomedir_helper is used to create the directory if it does not exist (similar
# to use of pam_mkhomedir.so). This flag is ignored for users with restricted
# shells, e.g., users mapped to a tacacs privilege level that has enforced
# per-command authorization (see the tacplus-restrict man page).
user_homedir=1
...
login=chap
```

```
cumulus@switch:~$ sudo nano /usr/share/pam-configs/tacplus
Name: Tacacs+ authentication
Default: yes
Priority: 514
Auth-Type: Primary
Auth:
        [default=ignore success=1] pam_succeed_if.so uid <= 1000 quiet
        [authinfo_unavail=ignore success=3 auth_err=ignore default=ignore]      pam_tacplus.so include=/etc/tacplus_servers login=chap protocol=ssh service=shell
Account-Type: Primary
Account:
        [default=ignore success=1] pam_succeed_if.so uid <= 1000 quiet
        [authinfo_unavail=ignore success=end perm_denied=bad default=ignore]    pam_tacplus.so include=/etc/tacplus_servers login=chap protocol=ssh service=shell
Session-Type: Additional
Session:
        [default=1 success=ignore] pam_succeed_if.so uid > 1000 quiet
        [authinfo_unavail=ignore success=ok default=ignore] pam_tacplus.so include=/etc/tacplus_servers login=login protocol=ssh service=shell
```

```
cumulus@switch:~$ sudo systemctl restart auditd
```

```
cumulus@switch:~$ sudo pam-auth-update –enable tacplus
```

The following example sets the timeout to 10 seconds and excludes the user `USER1` from going to the TACACS+ server for authentication:

```
cumulus@switch:~$ sudo nano /etc/tacplus_nss.conf
...
# The connection timeout for an NSS library should be short, since it is
# invoked for many programs and daemons, and a failure is usually not
# catastrophic.  Not set or set to a negative value disables use of poll().
# This follows the include of tacplus_servers, so it can override any
# timeout value set in that file.
# It's important to have this set in this file, even if the same value
# as in tacplus_servers, since tacplus_servers should not be readable
# by users other than root.
timeout=10
...
# This is a comma separated list of usernames that are never sent to
# a tacacs server, they cause an early not found return.
#
# "*" is not a wild card.  While it's not a legal username, it turns out
# that during pathname completion, bash can do an NSS lookup on "*"
# To avoid server round trip delays, or worse, unreachable server delays
# on filename completion, we include "*" in the exclusion list.
exclude_users=root,daemon,nobody,cron,radius_user,radius_priv_user,sshd,cumulus,quagga,frr,snmp,www-data,ntp,man,_lldpd,USER1,*
```

Cumulus Linux supports the following additional Linux parameters in the `etc/tacplus_nss.conf` file. Currently, there are no equivalent NVUE commands.

| Linux Parameter | Description |
| --------------- | ----------- |
| `include` | Configures a supplemental configuration file to avoid duplicating configuration information. You can include up to eight additional configuration files. For example: `include=/myfile/myname`. |
| `min_uid` | Configures the minimum user ID that the NSS plugin can look up. 0 specifies that the plugin never looks up uid 0 (root). Do not specify a value greater than the local TACACS+ user IDs (0 through 15). |

{{< /tab >}}
{{< /tabs >}}

## Configure TACACS+ Servers in Different VRFs

<!-- REVIEW: Drafted from the "HLD | CL 5.20 | #5134813 | Multi-VRF TACACS+ Support" design doc (rev 1.1, 2026-12-02; A. Kassem). The spec says final CLI tokens are subject to OM steering review (open question 3 on architecture sign-off is overdue), and the commands are not in the NVUE command reference yet, so they are unverified. The spec lists these as open: whether authorization and accounting are officially supported in multi-VRF mode (open question 1), IPv6 source IP (11), host names resolved in the caller's VRF (10), same server address in two VRFs (4), downgrade handling (14), and a login with a dead first server taking about 40 s on the final packages versus the spec's 5 s gate (open question 7). I wrote the failover timing and the 2 to 3 second timeout recommendation from the spec; confirm both before publishing. Delete this comment before publishing. -->

By default, Cumulus Linux uses one VRF (the global TACACS+ `vrf` setting, `mgmt`) to reach all TACACS+ servers. If that VRF loses connectivity, all servers become unreachable at the same time. You can configure a VRF and a source IP address for each TACACS+ server so that the switch uses servers in different VRFs, such as `default` and `mgmt`, at the same time. If the switch cannot reach a server, it tries the next server in priority order, even if that server is in a different VRF.

The settings for each server are:

| Setting | Description |
| ------- | ----------- |
| `vrf` | The VRF the switch uses to reach the server. If you do not set a VRF for the server, the switch uses the global TACACS+ `vrf`. |
| `source-ip` | The IPv4 address the switch uses as the source address when it connects to the server. The address must belong to the VRF of the server. If you do not set a source IP address for the server, the switch uses the global TACACS+ `source-ip`; if that is not set either, the kernel chooses the address. |

The following example configures server 10.10.10.10 in VRF `default` with source IP address 10.1.1.1 as the first server, and server 20.20.20.20 in VRF `mgmt` as the second server:

{{< tabs "TabID2701 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@switch:~$ nv set system aaa tacacs server 10.10.10.10 priority 1
cumulus@switch:~$ nv set system aaa tacacs server 10.10.10.10 vrf default
cumulus@switch:~$ nv set system aaa tacacs server 10.10.10.10 source-ip 10.1.1.1
cumulus@switch:~$ nv set system aaa tacacs server 10.10.10.10 secret <secret>
cumulus@switch:~$ nv set system aaa tacacs server 20.20.20.20 priority 2
cumulus@switch:~$ nv set system aaa tacacs server 20.20.20.20 vrf mgmt
cumulus@switch:~$ nv set system aaa tacacs server 20.20.20.20 secret <secret>
cumulus@switch:~$ nv set system aaa authentication order tacacs local
cumulus@switch:~$ nv config apply
```

To return a server to the global value, run the `nv unset system aaa tacacs server <server-id> vrf` or `nv unset system aaa tacacs server <server-id> source-ip` command.

{{< /tab >}}
{{< tab "Linux Commands ">}}

Add the `server_vrf` and `server_source_ip` parameters after the `server` line of the server in the `/etc/tacplus_servers` file. Each parameter applies to the `server` line that precedes it. The `vrf` and `source_ip` parameters remain the global values for servers that do not have their own.

```
cumulus@switch:~$ sudo nano /etc/tacplus_servers
timeout=5
secret=<secret>
server=10.10.10.10
server_vrf=default
server_source_ip=10.1.1.1
secret=<secret>
server=20.20.20.20
server_vrf=mgmt
vrf=mgmt
```

After you edit the file, restart `auditd`.

{{< /tab >}}
{{< /tabs >}}

When you apply the configuration, NVUE checks that:
- The VRF of each server exists.
- The source IP address of each server belongs to the VRF of that server. If you set a global source IP address and use servers in more than one VRF, NVUE rejects the configuration unless each server that is not in the VRF of that address has its own source IP address. After a reboot or an upgrade, NVUE shows a warning instead of rejecting the configuration.
- You do not delete or rename a VRF that a server uses.

{{%notice note%}}
- The switch tries servers in priority order, regardless of VRF, and fails over to the next server only when it cannot reach a server (a timeout, no route, a refused connection, or a protocol error). If the TACACS+ server rejects a password, the login ends and the switch does not try the next server.
- A server that does not answer costs the full `timeout` value for each connection the switch tries, and a login makes several connections. A login with an unreachable first server can take longer than 30 seconds. NVIDIA recommends that you set the `timeout` to 2 or 3 seconds when you use servers in different VRFs.
- Use IP addresses instead of host names for servers in a non-default VRF. The switch resolves host names in the VRF of the calling program, not in the VRF of the server.
- The source IP address must be an IPv4 address.
- Authorization and accounting with servers in different VRFs show a warning when you apply the configuration. If a session fails over to another server, the start and stop accounting records can reach different servers.
- You can configure a maximum of eight TACACS+ servers in total, in any number of VRFs.
- Before you downgrade to a release that does not support a VRF and source IP address for each server, unset the `vrf` and `source-ip` settings for each server.
{{%/notice%}}

To show the VRF and source IP address you configure for each server, run the `nv show system aaa tacacs server` command. A server that uses the global values shows no `vrf` or `source-ip`; the effective values are in the `/etc/tacplus_servers` file.

## TACACS+ Accounting

When you install the TACACS+ packages and configure the basic TACACS+ settings (set the server and shared secret), accounting is on and there is no additional configuration required.

TACACS+ accounting uses the `audisp` module, with an additional plugin for `auditd` and `audisp`. The plugin maps the `auid` in the accounting record to a TACACS login, which it bases on the `auid` and `sessionid`. The `audisp` module requires `libnss_tacplus` and uses the `libtacplus_map.so` library interfaces as part of the modified `libpam_tacplus` package.

Communication with the TACACS+ servers occurs with the `libsimple-tacact1` library, through `dlopen()`. A maximum of 240 bytes of command name and arguments send in the accounting record, due to the TACACS+ field length limitation of 255 bytes.

{{%notice note%}}
- All `sudo` commands run by TACACS+ users generate accounting records against the original TACACS+ login name.
- All Linux and NVUE commands result in an accounting record, including login commands and sub-processes of other commands. This can generate a lot of accounting records.
{{%/notice%}}

By default, Cumulus Linux sends accounting records to all servers. You can change this setting to send accounting records to the server that is first to respond:

{{< tabs "TabID248 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@switch:~$ nv set system aaa tacacs accounting send-records first-response
cumulus@switch:~$ nv config apply
```

To reset to the default configuration (send accounting records to all servers), run the `nv set system aaa tacacs accounting send-records all` command.

{{< /tab >}}
{{< tab "Linux Commands ">}}

1. Edit the `/etc/audisp/audisp-tac_plus.conf` file and change the `acct_all` parameter to 0:

   ```
   cumulus@switch:~$ sudo nano /etc/audisp/audisp-tac_plus.conf
   ...
   acct_all=0
   ```

2. Restart `auditd`:

   ```
   cumulus@switch:~$ sudo systemctl restart auditd
   ```

To reset to the default configuration (send accounting records to all servers), change the value of `acct_all` to 1 (`acct_all=1`).

{{< /tab >}}
{{< /tabs >}}

To disable TACACS+ accounting:

{{< tabs "TabID306 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@switch:~$ nv set system aaa tacacs accounting state disabled
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

1. Edit the `/etc/audit/plugins.d/audisp-tacplus.conf` file and change the `active` parameter to `no`:

   ```
   cumulus@switch:~$ sudo nano /etc/audit/plugins.d/audisp-tacplus.conf
   ...
   # default to enabling tacacs accounting; change to no to disable
   active = no
   ```

2. Restart `auditd`:

   ```
   cumulus@switch:~$ sudo systemctl restart auditd
   ```

{{< /tab >}}
{{< /tabs >}}

## Local Fallback Authentication

You can configure the switch to allow local fallback authentication for a user when the TACACS servers are unreachable, do not include the user for authentication, or have the user in the exclude user list.

To allow local fallback authentication for a user, add a local privileged user account on the switch with the same username as a TACACS user. A local user is always active even when the TACACS service is not running.

<!-- REVIEW: Drafted from the "FS – TACACS+ Reject No Local Fallback" functional specification (rev 1.0, 2026-11-05, P. Chaudhary; FR 5100806). The spec asks for an update to this section after the feature. The spec has no quality label, lists no sign-off, and first said the LDAP success jump problem for three orders (tacacs local ldap, radius tacacs local ldap, tacacs radius local ldap with lockout enabled, where a valid LDAP user is denied) is tracked separately; I did not document it. The 17 Dec email "Documentation post FR:TACACS+ Reject No Local Fallback [5.20]" says this FR resolves that issue, so the 5.20 page needs no known issue for it, and the timeout note below now includes the email guidance about authentication errors such as PAM error 7. The email gives no wording for the PAM error 7 case beyond that note; confirm the example. The spec says that a reject at the password step ends the login, and that a user that the server does not know continues to the next method. The Multiple TACACS+ Servers consideration on this page says the client tries the second server after an explicit failure; reconcile that statement with the spec before publishing. The Both TACACS+ and RADIUS AAA Clients consideration says Cumulus Linux does not attempt RADIUS login when both clients are installed; the spec notes that both PAM modules try their servers on a VM and intends to support all authentication orders. Confirm and update that statement. Delete this comment before publishing. -->

The authentication order you configure with the `nv set system aaa authentication order` command controls how the switch uses TACACS+, RADIUS, LDAP, and local authentication. For every authentication order that contains `tacacs`, with account lockout enabled or disabled:
- If a reachable TACACS+ server accepts the password, the login succeeds.
- If a reachable TACACS+ server rejects the user, the login fails. The switch does not try any method that follows `tacacs` in the authentication order (RADIUS, LDAP, or local). The switch accepts a local password after a reject only if `local` is before `tacacs` in the authentication order.
- If no TACACS+ server is reachable, or if the TACACS+ server does not know the user, authentication continues with the next method in the authentication order. The switch accepts a valid local password even if `local` is not in the authentication order, because Cumulus Linux adds `local` at the end.
- With account lockout enabled, a TACACS+ reject counts as a failed login attempt.

The behavior is the same for every service that uses the common authentication stack: SSH, console or serial login, `su`, and `sudo`. Users with a user ID of 1000 or lower, such as `root` and `cumulus`, do not use TACACS+ or RADIUS and authenticate locally only.

{{%notice note%}}
Some TACACS+ servers delay each reject by about 1 second to slow down password-guessing attacks. Set the TACACS+ `timeout` to a value that is longer than the time the server takes to reply, including this delay. Otherwise, the reply arrives after the timeout, the switch treats the server as unreachable, and authentication continues to the next method in the authentication order. For example, the switch can treat an authentication error such as PAM error 7 as an unreachable server. The default timeout is 5 seconds.
{{%/notice%}}

{{%notice note%}}
- If the TACACS server is unreachable when you use local fallback authentication, the login process might take a long time. To work around this issue, set the TACACS timeout to a low value (such as 1) with the `nv set system aaa tacacs timeout` command. Even with a low timeout value, you might experience a delay of approximately 20 to 30 seconds when logging in. The number of seconds might vary depending on the number of configured TACACS servers.
- When the authentication order is `tacacs local ldap`, `radius tacacs local ldap`, or `tacacs radius local ldap` and `lockout` is enabled, Cumulus Linux denies login to a valid LDAP user. This issue has no impact on how the switch handles TACACS+ rejects. NVIDIA tracks authentication order separately with the LDAP owners.
{{%/notice%}}

To configure local fallback authentication:

{{< tabs "TabID333 ">}}
{{< tab "NVUE Commands ">}}

Add a local privileged user account on the switch with the same username as a TACACS user. The following example enables the local privileged user to run `sudo` and NVUE commands. The TACACS account name is `tacadmin`.

```
cumulus@switch:~$ nv set system aaa user tacadmin role system-admin
cumulus@switch:~$ nv set system aaa user tacadmin password
Enter new password:
Confirm password:
cumulus@switch:~$ nv set system aaa user tacadmin full-name "FIRST LAST"
cumulus@switch:~$ nv config apply
```

{{< /tab >}}
{{< tab "Linux Commands ">}}

1. Edit the `/etc/nsswitch.conf` file to remove the keyword `tacplus` from the line starting with `passwd`. (You need to add the keyword back in step 3.)

    The following example shows the `/etc/nsswitch.conf` file with no `tacplus` keyword in the line starting with `passwd`.

    ```
    cumulus@switch:~$ sudo nano /etc/nsswitch.conf
    #
    # Example configuration of GNU Name Service Switch functionality.
    # If you have the `glibc-doc-reference' and `info' packages installed, try:
    # `info libc "Name Service Switch"' for information about this file.
    passwd:         files
    group:          tacplus files
    shadow:         files
    gshadow:        files
    ...
    ```

2. To enable the local privileged user to run `sudo` and NVUE commands, run the `adduser` commands shown below. In the example commands, the TACACS account name is tacadmin.

    {{%notice note%}}
The first `adduser` command prompts for information and a password. You can skip most of the requested information by pressing ENTER.
{{%/notice%}}

    ```
    cumulus@switch:~$ sudo adduser --ingroup tacacs tacadmin
    cumulus@switch:~$ sudo adduser tacadmin nvset
    cumulus@switch:~$ sudo adduser tacadmin nvapply
    cumulus@switch:~$ sudo adduser tacadmin sudo
    ```

3. Edit the `/etc/nsswitch.conf` file to add the keyword `tacplus` back to the line starting with `passwd` (the keyword you removed in the first step).

    ```
    cumulus@switch:~$ sudo nano /etc/nsswitch.conf
    #
    # Example configuration of GNU Name Service Switch functionality.
    # If you have the `glibc-doc-reference' and `info' packages installed, try:
    # `info libc "Name Service Switch"' for information about this file.
    passwd:         tacplus files
    group:          tacplus files
    shadow:         files
    gshadow:        files
    ...
    ```

4. Restart the `nvued` service with the following command:

    ```
    cumulus@switch:~$ sudo systemctl restart nvued
    ```

{{< /tab >}}
{{< /tabs >}}

<!-- vale off -->
## Local Per-command Authorization

TACACS+ per-command authorization lets you configure the commands that TACACS+ users at different privilege levels can run.
<!-- vale on -->
TACACS per-command authorization supports {{<link url="NVUE-CLI/#command-completion" text="NVUE tab completion, option listing (?), and command history navigation">}}.

The following command allows TACACS+ users at privilege level 0 to run the `nv` and `ip` commands.

{{< tabs "TabID392 ">}}
{{< tab "NVUE Commands ">}}

```
cumulus@switch:~$ nv set system aaa tacacs authorization 0 command ip 
cumulus@switch:~$ nv set system aaa tacacs authorization 0 command nv
cumulus@switch:~$ nv config apply
```

To show the per-command authorization settings, run the `nv show system aaa tacacs authorization` command:

```
cumulus@switch:~$ nv show system aaa tacacs authorization
Privilege Level  role          command
---------------  ------------  -------
0                nvue-monitor  ip     
                               nv  
```

{{%notice info%}}
- If you configure the switch domain name with the NVUE `nv set system dns domain` command, you must also configure the `hostname` command as an authorized command for users on the switch and on the TACACS+ server.
- When you configure per-command authorization on the switch, only define the initial word of the command tree to permit use of any commands starting with that word. For example, permitting the command `nv` allows the use of all NVUE commands beginning with `nv`. For more granular control of specific commands in the tree after the initial word, configure your TACACS+ server to permit or deny specific commands for a user or privilege level. Refer to your TACACS+ server's vendor documentation or vendor support for assistance configuring your server.
{{%/notice%}}

{{< /tab >}}
{{< tab "Linux Commands ">}}

```
cumulus@switch:~$ sudo tacplus-restrict -i -u tacacs0 -a ip nv
```

The `tacplus-auth` command handles authorization for each command. To make this an enforced authorization, change the TACACS+ log in to use a restricted shell, with a very limited executable search path. Otherwise, the user can bypass the authorization. The `tacplus-restrict` utility simplifies setting up the restricted environment.

The following table provides the `tacplus-restrict` command options:

| Option | Description |
|------- |------------ |
| `-i` | Initializes the environment. You only need to issue this option one time per username. |
| `-a` | You can invoke the utility with the `-a` option as often as you like. For each command in the `-a` list, the utility creates a symbolic link from `tacplus-auth` to the relative portion of the command name in the local bin subdirectory. You also need to enable these commands on the TACACS+ server (refer to your TACACS+ server documentation). It is common for the server to allow some options to a command, but not others. |
| `-f` | Re-initializes the environment. If you need to restart, run the `-f` option with `-i` to force re-initialization; otherwise, the utility ignores repeated use of `-i`.<br>During initialization:<br>- The user shell changes to `/bin/rbash`.<br>- The utility saves any existing dot files. |

After running this command, examine the `tacacs0` directory::

```
cumulus@switch:~$ sudo ls -lR ~tacacs0
total 12
lrwxrwxrwx 1 root root 22 Nov 21 22:07 ip -> /usr/sbin/tacplus-auth
lrwxrwxrwx 1 root root 22 Nov 21 22:07 nv -> /usr/sbin/tacplus-auth
```

Except for shell built-ins, privilege level 0 TACACS users can only run the `ip` and `nv` commands.

If you add commands with the `-a` option by mistake, you can remove them. The example below removes the `nv` command:

```
cumulus@switch:~$ sudo rm ~tacacs0/bin/nv
```

To remove all commands:

```
cumulus@switch:~$ sudo rm ~tacacs0/bin/*
```

{{< /tab >}}
{{< /tabs >}}

## Server-side Per-command Authorization

When you use server-side per-command authorization, Cumulus Linux sends every command that the TACACS+ user enters to the TACACS server for authorization before executing the command.

{{%notice note%}}
- You can use server-side per-command authorization together with specific command authorization so that Cumulus Linux authorizes certain commands locally and forwards all other commands *only* to the TACACS server.
- If the switch cannot reach any of the configured TACACS servers, the switch denies the command.
- The switch does not execute commands without explicit server authorization.
- If you configure the switch domain name with the NVUE `nv set system dns domain` command, you must also configure the `hostname` command as an authorized command for users on the switch and on the TACACS+ server.
{{%/notice%}}

By default, server-side per-command authorization is disabled for all privilege levels.

To enable server-side per-command authorization for a TACACS privilege level, run the `nv set system aaa tacacs authorization <priority-id> all-commands enabled` command.

The following example enables server-side authorization for all commands at privilege level 0:

```
cumulus@switch:~$ nv set system aaa tacacs authorization 0 all-commands enabled
cumulus@switch:~$ nv config apply
```

To disable server-side per-command authorization for a TACACS privilege level, run the `nv set system aaa tacacs authorization <priority-id> all-commands disabled` command:

```
cumulus@switch:~$ nv set system aaa tacacs authorization 0 all-commands disabled
cumulus@switch:~$ nv config apply
```

## Remove the TACACS+ Client Packages

To remove all the TACACS+ client packages, use the following commands:

```
cumulus@switch:~$ sudo -E apt-get remove tacplus-client
cumulus@switch:~$ sudo -E apt-get autoremove
```

To remove the TACACS+ client configuration files as well as the packages (which NVIDIA recommends), use this command:

```
cumulus@switch:~$ sudo -E apt-get autoremove --purge
```

## Troubleshooting

### Show TACACS+ Configuration

Run the following commands to show TACACS+ configuration:

- To show all TACACS+ configuration (NVUE hides server secret keys), run the `nv show system aaa tacacs` command.
- To show TACACS+ authentication configuration , run the `nv show system aaa tacacs authentication` command.
- To show TACACS+ accounting configuration , run the `nv show system aaa tacacs accounting` command.
- To show TACACS+ server configuration, run the `nv show system aaa tacacs server` command.
- To show TACACS+ server priority configuration, run the `nv show system aaa tacacs server <priority-id>` command.
- To show the list of users excluded from TACACS+ server authentication, run the `nv show system aaa tacacs exclude-user` command.

The following example command shows all TACACS+ configuration:

```
cumulus@switch:~$ nv show system aaa tacacs
                    applied
------------------  -------
state               disabled    
debug-level         0      
timeout             5      
vrf                 mgmt   
accounting                 
  state             disabled    
authentication             
  mode              pap    
  per-user-homedir  disabled    
[server]            5      
[server]            10 
```

The following command shows the list of users excluded from TACACS+ server authentication:

```
cumulus@switch:~$ nv show system aaa tacacs exclude-user
          applied
--------  -------
username  USER1  
```

### Basic Server Connectivity or NSS Issues

You can use the `getent` command to determine if you configured TACACS+ correctly and if the local password is in the configuration files. In the example commands below, the cumulus user represents the local user, while cumulusTAC represents the TACACS user.

To look up the username within all NSS methods:

```
cumulus@switch:~$ sudo getent passwd cumulusTAC
cumulusTAC:x:1016:1001:TACACS+ mapped user at privilege level 15,,,:/home/tacacs15:/bin/bash
```

To look up the user within the local database only:

```
cumulus@switch:~$ sudo getent -s compat passwd cumulus
cumulus:x:1000:1000:cumulus,,,:/home/cumulus:/bin/bash
```

To look up the user within the TACACS+ database only:

```
cumulus@switch:~$ sudo getent -s tacplus passwd cumulusTAC
cumulusTAC:x:1016:1001:TACACS+ mapped user at privilege level 15,,,:/home/tacacs15:/bin/bash
```

If TACACS+ is not working correctly, you can use debugging. Add the `debug=1` parameter to the `/etc/tacplus_servers` and `/etc/tacplus_nss.conf` files; see the Linux Commands under {{<link url="#optional-tacacs-configuration" text="Optional TACACS+ Configuration">}} above. You can also add `debug=1` to individual `pam_tacplus` lines in `/etc/pam.d/common*`.

All log messages are in `/var/log/syslog`.

### Incorrect Shared Key

The TACACS client on the switch and the TACACS server must have the same shared secret key. If this key is incorrect, the following message prints to `syslog`:

```
2017-09-05T19:57:00.356520+00:00 leaf01 sshd[3176]: nss_tacplus: TACACS+ server 192.168.0.254:49 read failed with protocol error (incorrect shared secret?) user cumulus
```
<!-- vale off -->
### Debug Issues with Per-command Authorization
<!-- vale on -->
To debug TACACS user command authorization, have the TACACS+ user enter the following command at a shell prompt, then try the command again:

```
tacuser0@switch:~$ export TACACSAUTHDEBUG=1
```

The `export TACACSAUTHDEBUG=1` command outputs error messages for commands authorized for the TACACS+ user running the command.

To disable debugging:

```
tacuser0@switch:~$ export -n TACACSAUTHDEBUG
```

### Debug Issues with Accounting Records

If you add or delete TACACS+ servers from the configuration files, make sure you notify the `audisp` plugin with this command:

```
cumulus@switch:~$ sudo killall -HUP audisp-tacplus
```

If accounting records do not send, add *debug=1* to the `/etc/audisp/audisp-tac_plus.conf` file, then run the command above to notify the plugin. Ask the TACACS+ user to run a command and examine the end of `/var/log/syslog` for messages from the plugin. You can also check the auditing log file `/var/log/audit audit.log` to be sure the auditing records exist. If the auditing records do not exist, restart the audit daemon with:

```
cumulus@switch:~$ sudo systemctl restart auditd.service
```

### TACACS+ Package Descriptions

Cumulus Linux uses the following packages for TACACS.

| <div style="width:280px">Package | Description|
|--------|---------|
| `audisp-tacplus` | Uses auditing data from `auditd` to send accounting records to the TACACS+ server and starts as part of `auditd`. |
| `libtac2` | Provides basic TACACS+ server utility and communication routines. |
| `libnss-tacplus` | Provides an interface between `libc` username lookups, the mapping functions, and the TACACS+ server. |
| `tacplus-auth` | Includes the `tacplus-restrict` setup utility, which enables you to perform per-command TACACS+ authorization. Per-command authorization is not the default. |
| `libpam-tacplus` | Provides a modified version of the standard Debian package. |
| `libtacplus-map1` | Provides mapping between local and TACACS+ users on the server. The package:</br>- Sets the immutable `sessionid` and auditing UID to ensure that you can track the original user through multiple processes and privilege changes.</br>- Sets the auditing `loginuid` as immutable.</br>- Creates and maintains a status database in `/run/tacacs_client_map` to manage and lookup mappings. |
| `libsimple-tacacct1` | Provides an interface for programs to send accounting records to the TACACS+ server. `audisp-tacplus` uses this package. |
| `libtac2-bin` | Provides the `tacc` testing program and TACACS+ man page. |

### TACACS+ Client Configuration Files

The following table describes the TACACS+ client configuration files that Cumulus Linux uses.

| <div style="width:250px">Filename | Description |
|----------|-------------|
| `/etc/tacplus_servers` | The primary file that requires configuration after installation. All packages with `include=/etc/tacplus_servers` parameters use this file. Typically, this file contains the shared secrets; make sure that the Linux file mode is 600. |
| `/etc/nsswitch.conf` | When the `libnss_tacplus` package installs, this file configures tacplus lookups through `libnss_tacplus`. If you replace this file by automation, you need to add tacplus as the first lookup method for the *passwd* database line. |
| `/etc/tacplus_nss.conf` |Sets the basic parameters for `libnss_tacplus`. The file includes a debug variable for debugging NSS lookups separately from other client packages. |
| `/usr/share/pam-configs/tacplus` | The configuration file for `pam-auth-update` to generate the files in the next row. The file uses these configurations at `login`, by `su`, and by `ssh`. |
| `/etc/pam.d/common-*` | The `/etc/pam.d/common-*` files update for `tacplus` authentication. The files update with `pam-auth-update` when you install or remove `libpam-tacplus`. |
| `/etc/sudoers.d/tacplus` | Allows TACACS+ privilege level 15 users to run commands with `sudo`. The file includes an example (commented out) of how to enable privilege level 15 TACACS users to use `sudo` without a password and provides an example of how to enable all TACACS users to run specific commands with sudo. Only edit this file with the `visudo -f /etc/sudoers.d/tacplus` command. |
| `/etc/audisp/plugins.d/audisp-tacplus.conf` | The `audisp` plugin configuration file. You do not need to modify this file. |
| `/etc/audisp/audisp-tac_plus.conf` | The TACACS+ server configuration file for accounting. You do not need to modify this file. You can use this configuration file when you only want to debug TACACS+ accounting issues, not all TACACS+ users. |
| `/etc/audit/rules.d/audisp-tacplus.rules` | The `auditd` rules for TACACS+ accounting. The `augenrules` command uses all rule files to generate the rules file.|
| `/etc/audit/audit.rules`|The audit rules file that generate when you install `auditd`. |

## Considerations

<!--### TACACS+ Client Is only Supported through the Management Interface

The TACACS+ client is only supported through the management interface on the switch: eth0, eth1, or the VRF management interface. The TACACS+ client is not supported through bonds, switch virtual interfaces (SVIs), or switch port interfaces (swp).-->

### Multiple TACACS+ Users

If two or more TACACS+ users log in simultaneously with the same privilege level, while the accounting records are correct, a lookup on either name matches both users, while a UID lookup only returns the user that logs in first.

As a result, any processes that either user runs apply to both and all files either user creates apply to the first name matched. This is similar to adding two local users to the password file with the same UID and GID and is an inherent limitation of using the UID for the base user from the password file.

{{%notice note%}}
The current algorithm returns the first name matching the UID from the mapping file; either the first or the second user that logs in.
{{%/notice%}}

To work around this issue, you can use the switch audit log or the TACACS server accounting logs to determine which processes and files each user creates.

- For commands that do not execute other commands (for example, changes to configurations in an editor or actions with tools like `clagctl` and vtysh), there is no additional accounting.
- Per-command authorization is at the most basic level (Cumulus Linux uses standard Linux user permissions for the local TACACS users and only privilege level 15 users can run `sudo` commands by default).

The Linux `auditd` system does not always generate audit events for processes when terminated with a signal (with the `kill` system call or internal errors such as SIGSEGV). As a result, processes that exit on a signal that you do not handle, generate a STOP accounting record.

### Issues with the deluser Command

TACACS+ and other non-local users that run the `deluser` command with the `--remove-home` option see the following error:

```
tacuser0@switch: deluser --remove-home USERNAME
userdel: cannot remove entry 'USERNAME' from /etc/passwd
/usr/sbin/deluser: `/usr/sbin/userdel USERNAME' returned error code 1. Exiting
```

The command does remove the home directory. The user can still log in on that account but does not have a valid home directory. This is a known upstream issue with the `deluser` command for all non-local users.

Only use the `--remove-home` option with the `user_homedir=1` configuration command.

### Both TACACS+ and RADIUS AAA Clients

When you install both the TACACS+ and the RADIUS AAA client, Cumulus Linux does not attempt RADIUS login. As a workaround, do not install both the TACACS+ and the RADIUS AAA client on the same switch.

### TACACS+ and PAM

PAM modules and an updated version of the `libpam-tacplus` package configure authentication initially. When you install the package, the `pam-auth-update` command updates the PAM configuration in `/etc/pam.d`. If you make changes to your PAM configuration, you need to integrate these changes. If you also use LDAP with the `libpam-ldap` package, you need to edit the PAM configuration with the LDAP and TACACS ordering you prefer. The `libpam-tacplus` package ignore rules and the values in `success=2` require adjustments to ignore LDAP rules.

The TACACS+ privilege attribute `priv_lvl` determines the privilege level for the user that the TACACS+ server returns during the user authorization exchange. The client accepts the attribute in either the mandatory or optional forms and also accepts `priv-lvl` as the attribute name. The attribute value must be a numeric string in the range 0 to 15, with 15 the most privileged level.

{{%notice note%}}
By default, TACACS+ users at privilege levels other than 15 cannot run `sudo` commands and can only run commands with standard Linux user permissions.
{{%/notice%}}

{{%notice warning%}}
You can edit the `/etc/pam.d/common-*` files manually. However, if you run `pam-auth-update` again after making the changes, the update fails. Only configure `/usr/share/pam-configs/tacplus`, then run `pam-auth-update`.
{{%/notice%}}

### NSS Plugin

With `pam_tacplus`, TACACS+ authenticated users can log in without a local account on the system using the NSS plugin that comes with the `tacplus_nss` package. The plugin uses the mapped `tacplus` information if the user is not in the local password file, provides the `getpwnam()` and `getpwuid()`entry points, and uses the TACACS+ authentication functions.

The plugin asks the TACACS+ server if it knows the user, and then for relevant attributes to determine the privilege level of the user. When you install the `libnss_tacplus` package, `nsswitch.conf` changes to set `tacplus` as the first lookup method for `passwd`. If you change the order, lookups return the local accounts, such as `tacacs0`

If TACACS+ server does not find the user, it uses the `libtacplus.so` exported functions to do a mapped lookup. The privilege level appends to `tacacs` and the lookup searches for the name in the local password file. For example, privilege level 15 searches for the tacacs15 user. If the TACACS+ server finds the user, it adds information for the user in the password structure.

If the TACACS+ server does not find the user, it decrements the privilege level and checks again until it reaches privilege level 0 (user `tacacs0`). This allows you to use only the two local users `tacacs0` and `tacacs15`, for minimal configuration.

### TACACS+ Client Sequencing

Cumulus Linux requires the following information at the beginning of the AAA sequence:

- Whether the user is a valid TACACS+ user
- The user privilege level

For non-local users (users not in the local password file) you need to send a TACACS+ authorization request as the first communication with the TACACS+ server, before authentication and before the user logging in requests a password.

You need to configure certain TACACS+ servers to allow authorization requests before authentication. Contact your TACACS+ server vendor for information.

### Multiple TACACS+ Servers

If you configure multiple TACACS+ servers, both *authentication* and *authorization* allow for fall through; if the first reachable server explicitly fails to authenticate or authorize the user, the client tries the second server, and so on.

{{%notice note%}}
The TACACS+ client implementation that forwards or retries a request with an alternate TACACS+ server after receiving a failure (FAIL) response is not compliant with the behavior defined in {{<exlink url="https://datatracker.ietf.org/doc/html/rfc8907" text="RFC 8907">}}.
{{%/notice%}}

### Local Fallback and User Home Directory

To avoid home directory permission issues, NVIDIA recommends you do not configure both local fallback authentication and enable a home directory for a user.
