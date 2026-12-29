---
title: User Account
author: Cumulus Networks
weight: 1070

type: nojsscroll
---
<style>
h { color: RGB(118,185,0)}
</style>
{{%notice note%}}
The `nv unset` commands remove the configuration you set with the equivalent `nv set` commands. This guide only describes an `nv unset` command if it differs from the `nv set` command.
{{%/notice%}}

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa authentication restrictions lockout-reattempt</h>

Configures how long (in seconds) an account stays locked after it reaches `lockout-attempts` failed logins. You can specify a value between 0 and 99999. The default value is 15 seconds. A value of `0` results in a 1 second lockout, which effectively disables the protection.

### Version History

Introduced in Cumulus Linux 5.15.0

### Example

```
cumulus@switch:~$ nv set system aaa authentication restrictions lockout-reattempt 5
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa authentication restrictions fail-delay</h>

Adds a delay (in seconds) to the response of each failed login. It does not change the lockout duration (`lockout-reattempt`). You can set a value between 0 and 999. By default, the failure delay is disabled (set to 0 seconds).

### Version History

Introduced in Cumulus Linux 5.15.0

### Example

```
cumulus@switch:~$ nv set system aaa authentication restrictions fail-delay 5
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa authentication restrictions lockout-attempts</h>

Configures the maximum number of failed login attempts allowed before the switch locks a user out. You can specify a value between 3 and 999. The default value is 5.

### Version History

Introduced in Cumulus Linux 5.15.0

### Example

```
cumulus@switch:~$ nv set system aaa authentication restrictions lockout-attempts 10
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa authentication restrictions lockout-state</h>

Enables and disables user authentication restrictions.

AAA authentication restrictions are enabled by default to limit login attempts and prevent unauthorized access.

After `lockout-attempts` consecutive failed logins (the default is 5) within 15 minutes, the switch locks the account for `lockout-reattempt` seconds (the default is 15). During this time, the switch refuses all login attempts, including attempts with the correct password. The account then unlocks automatically and the failure count starts again. To unlock the account earlier, run the `nv action clear system aaa authentication restrictions user <username>` command. To slow down password guessing, increase the `lockout-reattempt` value.

### Version History

Introduced in Cumulus Linux 5.15.0

### Example

```
cumulus@switch:~$ nv set system aaa authentication restrictions lockout-state disabled
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa class \<class-id\></h>

Configures the authentication class.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<class-id>`    |  The name of the class. |

### Version History

Introduced in Cumulus Linux 5.7.0

### Example

```
cumulus@switch:~$ nv set system aaa class class1
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa class \<class-id\> action</h>

Configures the `allow` or `deny` action for the specified class.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<class-id>`    |  The name of the class. |

### Version History

Introduced in Cumulus Linux 5.7.0

### Example

```
cumulus@switch:~$ nv set system aaa class class2 action allow
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa class \<class-id\> command-path \<command-path-id\></h>

Configures the command path for the specified class.

Command paths, which Cumulus Linux bases on the objects in the NVUE declarative model and, which are the same as URI paths; for example; you can use the `/vrf/` command path to allow or deny a user access to all VRFs, or `/system/nat` to allow or deny a user access to NAT configuration. Use the tab key to see available command paths (`nv set system aaa class <class-name> command-path / <<press tab>>`).

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<class-id>`    |  The name of the class. |
| `<command-path-id>`  |  The command path. |

### Version History

Introduced in Cumulus Linux 5.7.0

### Example

```
cumulus@switch:~$ nv set system aaa class class1 command-path /interface/ 
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa class \<class-id\> command-path \<command-path-id\> permission</h>

Configures the permissions for the command path for the specified class.

You can specify `ro` to run show commands, `rw` to run set, unset, and apply commands, `act` to run action commands, or `all` to run all commands. The default permission setting is `all`.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<class-id>`    |  The name of the class. |
| `<command-path-id>`  |  The name of the class. |

### Version History

Introduced in Cumulus Linux 5.7.0

### Example

```
cumulus@switch:~$ nv set system aaa class class1 command-path /interface/*/acl/ permission ro
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa class \<class-id\> os-command \<os-command-id\></h>

Configures an OS command that users in the specified class can run.

### Command Syntax

| Syntax |  Description   |
| ---------  | -------------- |
| `<class-id>` |  The name of the class. |
| `<os-command-id>` |  The OS command name. |

### Version History

Introduced in Cumulus Linux 5.19.0

### Example

```
cumulus@switch:~$ nv set system aaa class netops os-command restart-frr
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa class \<class-id\> os-command \<os-command-id\> command</h>

Configures the complete Linux command that users in the class can run without a password. Specify an absolute executable path followed by its permitted arguments, in order.

### Command Syntax

| Syntax |  Description   |
| ---------  | -------------- |
| `<class-id>` |  The name of the class. |
| `<os-command-id>` |  The OS command name. |

### Version History

Introduced in Cumulus Linux 5.19.0

### Example

```
cumulus@switch:~$ nv set system aaa class netops os-command restart-frr command /usr/bin/systemctl restart frr
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa role \<role-id\></h>

Configues a role. A role is a virtual identifier for multiple classes (groups). You can assign only one role for a user. For example, for a user that can manage interfaces, you can create a role called `IFMgr`.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<role-id>` |  The name of the role. |

### Version History

Introduced in Cumulus Linux 5.7.0

### Example

```
cumulus@switch:~$ nv set system aaa role ROLE1
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa role \<role-id\> class \<class-id\></h>

Assigns the specified class to the role.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<role-id>` |  The name of the role. |
| `<class-id>`    |  The name of the class. |

### Version History

Introduced in Cumulus Linux 5.7.0

### Example

```
cumulus@switch:~$ nv set system aaa role ROLE1 class class1
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa user \<user-id\> full-name \<value\></h>

Configures the full name for the specified user account. If the full name includes more than one name, either separate the names with a hyphen (FIRST-LAST) or enclose the full name in quotes ("FIRST LAST").

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<user-id>`  |  The user account. |

### Version History

Introduced in Cumulus Linux 5.4.0

### Example

```
cumulus@switch:~$ nv set system aaa user admin2 full-name "FIRST LAST"
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa user \<user-id\> hashed-password</h>

Configures a hashed text password for the specified user account. You must specify the hashed password in Linux crypt format; the password must be a minimum of 15 to 20 characters long and must include special characters, digits, lower case alphabetic letters, and more.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<user-id>`  |  The user account. |

### Version History

Introduced in Cumulus Linux 5.4.0

### Example

```
cumulus@switch:~$ nv set system aaa user admin2 hashed-password '$1$/ETjhZMJ$P73qhBZEYP20mKnRkhBol0'
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa user \<user-id\> password</h>

Configures a plain text password for the specified user account by prompting you to enter a new password and to confirm the password.

You can also run the `nv set system aaa user <user-id> password <plain-text-password>` command to specify the plain text password inline. This command bypasses the Enter new password and Confirm password prompts but displays the plain text password as you type it.

NVUE hashes the plain text password and stores the value as a hashed password.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<user-id>`  |  The user account. |

### Version History

Introduced in Cumulus Linux 5.4.0

### Example

```
cumulus@switch:~$ nv set system aaa user admin2 password
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa user \<user-id\> role</h>

Configures the role for the user accounts configured on the switch and the groups to which they belong. You can specify `system-admin`, `nvue-admin`, and `nvue-monitor`.

{{%notice note%}}
In Cumulus Linux 5.13 and later, when you change the role for a user, Cumulus Linux terminates their session (including the SSH session) and they have to reauthenticate. For example, if you change the role for a user from `nvue-admin` to `nvue-monitor`, if the user tries to run an `nv set` command, their session disconnects and they have to reauthenticate.
{{%/notice%}}

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<user-id>`  |  The user account. |

### Version History

Introduced in Cumulus Linux 5.4.0

### Example

```
cumulus@switch:~$ nv set system aaa user admin2 nvue-monitor
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa user \<user-id\> spiffe-id \<spiffe-id\></h>

Configures a SPIFFE ID for the user account instead of a password.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<user-id>`  |  The user account. |
| `<spiffe-id>`  |  The SPIFFE ID mapped to the user. |

### Version History

Introduced in Cumulus Linux 5.12.0

### Example

```
cumulus@switch:~$ nv set system aaa user admin2 spiffe-id spiffe://acme.com/billing/payments
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa user \<user-id\> ssh cert-auth principals</h>

Sets the principals for certificate-based authorization for the user.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<user-id>`  |  The user account. |

### Version History

Introduced in Cumulus Linux 5.13.0

### Example

```
cumulus@switch:~$ nv set system aaa user ADMIN1 ssh cert-auth principals aaa
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa user \<user-id\> ssh cert-auth state</h>

Enables and disables SSH certificate-based authorization for the user.

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<user-id>`  |  The user account. |

### Version History

Introduced in Cumulus Linux 5.13.0

### Example

```
cumulus@switch:~$ nv set system aaa user ADMIN1 ssh cert-auth state enabled
```

<HR STYLE="BORDER: DASHED RGB(118,185,0) 0.5PX;BACKGROUND-COLOR: RGB(118,185,0);HEIGHT: 4.0PX;"/>

## <h>nv set system aaa user \<user-id\> state</h>

Enables and disables the user account for the switch. You can specify `enabled` or `disabled`.

{{%notice note%}}
- In Cumulus Linux 5.10 and earlier, this command is `nv set system aaa user <user-id> enable on` or `nv set system aaa user <user-id> enable off`.
- In Cumulus Linux 5.14 and earlier, you specify `enable on` or `enable off` instead of `state enabled` or `state disabled`.
{{%/notice%}}

### Command Syntax

| Syntax |  Description   |
| --------- | -------------- |
| `<user-id>`  |  The user account. |

### Version History

Introduced in Cumulus Linux 5.4.0

### Example

```
cumulus@switch:~$ nv set system aaa user admin2 state enabled
```
