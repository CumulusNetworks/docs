---
title: User Account
author: Cumulus Networks
weight: 680

type: nojsscroll
---
<style>
h { color: RGB(118,185,0)}
</style>

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa</h>

Shows a list of the user accounts configured on the switch.

### Version History

Introduced in Cumulus Linux 5.4.0

### Example

```
cumulus@switch:~$ nv show system aaa
                        operational      applied                   
----------------------  ---------------  --------------------------
tacacs                                                             
  enable                off              off                       
radius                                                             
  enable                off              off                       
  accounting                                                       
    state               disabled                                   
ldap                                                               
  vrf                                    mgmt                      
  bind-dn                                                          
  base-dn                                ou=users,dc=example,dc=com
  referrals                              off                       
  scope                                  sub                       
  port                                   389                       
  timeout-bind                           5                         
  timeout-search                         5                         
  version                                3                         
  [hostname]                                                       
  ssl                                                              
    mode                                 none                      
    port                                 636                       
    cert-verify                          enabled                   
    ca-list                              default                   
    tls-ciphers                          all                       
    crl-check                            none                      
[authentication-order]  1                                          
[user]                  Debian-snmp                                
[user]                  _apt                                       
[user]                  _lldpd                                     
[user]                  backup                                     
[user]                  bin                                        
[user]                  cumulus          cumulus                   
[user]                  daemon                                     
[user]                  dnsmasq                                    
[user]                  frr
...
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa authentication restrictions</h>

Shows the current AAA restriction configuration.

AAA authentication restrictions are enabled by default to limit login attempts and prevent unauthorized access.

After `lockout-attempts` consecutive failed logins (the default is 5) within 15 minutes, the switch locks the account for `lockout-reattempt` seconds (the default is 15). During this time, the switch refuses all login attempts, including attempts with the correct password. The account then unlocks automatically and the failure count starts again. To unlock the account earlier, run the `nv action clear system aaa authentication restrictions user <username>` command. To slow down password guessing, increase the `lockout-reattempt` value.

### Version History

Introduced in Cumulus Linux 5.15.0

### Example

```
cumulus@switch:~$ nv show system aaa authentication restrictions 
                   operational  applied
-----------------  -----------  -------
lockout-state      enabled      enabled
fail-delay         0            0      
lockout-reattempt  15           15     
lockout-attempts   5            5 
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa authentication-order</h>

Shows the authentication order for the user accounts configured on the switch.

### Version History

Introduced in Cumulus Linux 5.4.0

### Example

```
cumulus@switch:~$ nv show system aaa authentication-order
Index  Method
-----  ------
1      tacacs
2      local
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa authentication-order \<priority-id\></h>

Shows information about the authentication order.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<priority-id>`    |  The priority ID. |

### Version History

Introduced in Cumulus Linux 5.4.0

### Example

```
cumulus@switch:~$ nv show system aaa authentication-order 5
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa class</h>

Shows all the classes configured on the switch. A class is similar in concept to a Linux group. Creating and managing classes is the simplest way to configure multiple users simultaneously, especially when configuring permissions.

A class consists of:
- Command paths, which Cumulus Linux bases on the objects in the NVUE declarative model and, which are the same as URI paths; for example; you can use the `/vrf/` command path to allow or deny a user access to all VRFs, or `/system/nat` to allow or deny a user access to NAT configuration. Use the tab key to see available command paths (`nv set system aaa class <class-name> command-path / <<press tab>>`).
- Permissions for the command paths: (`ro`) to run show commands, (`rw`) to run set, unset, and apply commands, (`act`) to run action commands, or (`all`) to run all commands. The default permission setting is `all`.

### Version History

Introduced in Cumulus Linux 5.7.0

### Example

```
cumulus@switch:~$ nv show system aaa class
Class Name  Command Path        Permission  Action
----------  ------------------  ----------  ------
class1      /interface/         all         allow 
            /interface/*/acl/   ro                
            /interface/*/ptp/   ro                
class2      /system/            ro          allow 
            /vrf/               rw                
class3      /interface/*/evpn/  rw          deny  
            /interface/*/qos/   rw                
nvapply     /                   all         allow 
nvshow      /                   ro          allow 
sudo        /                   all         allow 
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa class \<class-id\></h>

Shows the configuration and state of the command paths for a specific class.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<class-id>`    |  The name of the class. |

### Version History

Introduced in Cumulus Linux 5.7.0

### Example

```
cumulus@switch:~$ nv show system aaa class class3
               applied           
--------------  ------------------
action          deny              
[command-path]  /interface/*/evpn/
[command-path]  /interface/*/qos/
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa class \<class-id\> command-path</h>

Shows the command paths configured for the specified class.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<class-id>`    |  The name of the class. |

### Version History

Introduced in Cumulus Linux 5.7.0

### Example

```
cumulus@switch:~$ nv show system aaa class class1 command-path
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa class \<class-id\> command-path \<command-path-id\></h>

Shows the configuration for a command path for the specified class.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<class-id>`    |  The name of the class. |
| `<command-path-id>`  |  The command path. |

### Version History

Introduced in Cumulus Linux 5.7.0

### Example

```
cumulus@switch:~$ nv show system aaa class class1 command-path /vrf/
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa class \<class-id\> os-command</h>

Shows the configuration and state of the OS commands for the specified class.

### Command Syntax

| Syntax |  Description   |
| ---------  | -------------- |
| `<class-id>` |  The name of the class. |

### Version History

Introduced in Cumulus Linux 5.19.0

### Example

```
cumulus@switch:~$ nv show system aaa class netops os-command
nv show system aaa class netops os-command
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa class \<class-id\> os-command \<os-command-id\></h>

Shows the configuration and state of a specific OS command for the specified class.

### Command Syntax

| Syntax |  Description   |
| ---------  | -------------- |
| `<class-id>` |  The name of the class. |
| `<os-command-id>` |  The OS command name. |

### Version History

Introduced in Cumulus Linux 5.19.0

### Example

```
cumulus@switch:~$ nv show system aaa class netops os-command restart-frr
No Data
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa role</h>

Shows the roles configured on the switch and the groups to which they belong.

### Version History

Introduced in Cumulus Linux 5.4.0

### Example

```
cumulus@switch:~$ nv show system aaa role
Role          groups      
------------  ------------
nvue-admin    nvapply     
nvue-monitor  nvshow      
system-admin  sudo,nvapply
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa role \<role-id\></h>

Shows the permissions allowed for the specified role.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<role-id>`    |  The role ID. |

### Version History

Introduced in Cumulus Linux 5.4.0

### Example

```
cumulus@switch:~$ nv show system aaa role nvue-monitor
        operational  applied
------  -----------  -------
groups  nvshow
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa role \<role-id\> class</h>

Shows the classes assigned to the specified user role.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<role-id>` |  The name of the role. |

### Version History

Introduced in Cumulus Linux 5.7.0

### Example

```
cumulus@switch:~$ nv show system aaa role role1 class
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa role \<role-id\> class \<class-id\></h>

Shows configuration of a specific class assigned to the specified role.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<role-id>` |  The name of the role. |
| `<class-id>` |  The name of the class. |

### Version History

Introduced in Cumulus Linux 5.7.0

### Example

```
cumulus@switch:~$ nv show system aaa role role1 class class1
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa user</h>

Shows the user accounts configured on the switch and their roles.

### Version History

Introduced in Cumulus Linux 5.4.0

### Example

```
cumulus@switch:~$ nv show system aaa user
Username          Full-name                                     Role     enable  Summary
----------------  --------------------------------------------  -------  ------  -------
_apt                                                            Unknown  system         
_lldpd                                                          Unknown  system         
backup            backup                                        Unknown  system         
bin               bin                                           Unknown  system         
cumulus           cumulus,,,                                    Unknown  on             
daemon            daemon                                        Unknown  system         
dnsmasq           dnsmasq,,,                                    Unknown  system         
frr               Frr routing suite,,,                          Unknown  system         
games             games                                         Unknown  system         
gnats             Gnats Bug-Reporting System (admin)            Unknown  system         
irc               ircd                                          Unknown  system
...
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa user \<user-id\></h>

Shows information about a specific user account, such as the role and full name.

In Cumulus Linux 5.17 and later, you can view the hashed password for the user in the original form instead of with obfuscated values (asterisks) with the `--privileged` option; for example `nv show system aaa user cumulus --privileged`. You must have sudo privileges to view the hashed password.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<user-id>`    |  The user account. |

### Version History

Introduced in Cumulus Linux 5.4.0

### Example

```
cumulus@switch:~$ nv show system aaa user cumulus
                 operational   applied     
---------------  ------------  ------------
state            enabled       enabled     
role             system-admin  system-admin
full-name        cumulus,,,    cumulus,,,  
hashed-password  *             *
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa user \<user-id\> spiffe-id</h>

Shows all SPIFFE IDs for the specified user.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<user-id>`    |  The user account. |

### Version History

Introduced in Cumulus Linux 5.12.0

### Example

```
cumulus@switch:~$ nv show system aaa user cumulus spiffe-id 
No Data
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa user \<user-id\> ssh</h>

Shows SSH information about the specified user account.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<user-id>`    |  The user account. |

### Version History

Introduced in Cumulus Linux 5.4.0

### Example

```
cumulus@switch:~$ nv show system aaa user admin2 ssh
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa user \<user-id\> ssh authorized-key</h>

Shows the SSH authorized key for the specified user account.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<user-id>`    |  The user account. |

### Version History

Introduced in Cumulus Linux 5.4.0

### Example

```
cumulus@switch:~$ nv show system aaa user admin2 ssh authorized-key
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv show system aaa user \<user-id\> ssh authorized-key \<ssh-authorized-key-id\></h>

Shows information about a specific SSH authorized key for the specified user account.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<user-id>`    |  The user account. |
| `<ssh-authorized-key-id>`    |  The SSH authorized key ID. |

### Version History

Introduced in Cumulus Linux 5.4.0

### Example

```
cumulus@switch:~$ nv show system aaa user admin2 ssh authorized-key prod_key key 1234
```
