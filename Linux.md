# Linux

System info:
```shell
# OS system release
$ uname -r
```

## User management

User info:
```shell
# Info on current user
$ id
# Currently logged in users
$ who
# Historical summary of user access
$ last
```

`/etc/passwd` contains a list of users with UID, GID, home directory and
default shell. `/etc/shadow` also contains the password (hashed). `/etc/group`
contains a list of groups and members.

User can be disabled by setting its login shell to `/bin/nologin` (or
`/sbin/nologin`):
```shell
$ usermod -s /bin/nologin <name>
```

```shell
# Change user password (new one will be prompted)
$ passwd <name>
```

`useradd` is native binary compiled with the system. `adduser` is a perl script
which uses useradd binary in back-end.

getent - Get entries from administrative database.
## SSH

`/etc/ssh/sshd_config` - configuration file for SSH service (on the server).

## sudo

`visudo` command can be used to manage users/permissions regarding usage of
sude. User `sudo update-alternatives --config editor` to update default editor.

`/etc/sudoers` persists all current rules. Entries have 3 fields:
1. username or group (starts with `%`) the rule applies to
2. the host, user and group the command can run as, `host=(user:group)` -
  default ALL assume the localhost and all users and groups, e.g.
  `ALL=(ALL:ALL)`
3. command that can be run as root

```
# Allow to run any command
admin ALL=(ALL:ALL) ALL
# Allow to run a single command
intern localhost=/usr/bin/shutdown -r now
# Disable password prompt for running sudo command
user1 ALL=(ALL:ALL) NOPASSWD:ALL
```

## Linux Namespaces

Each systems initially has one single namespace, where all system resources are
shared. Additional namespaces can be created on demand.

There are multiple kinds on namespaces; a given process belong to one namespace
of each kind (each isolating a certain group of resources):
+ Mount (mnt)
+ Process ID (pid)
+ Network (net) - each network interface belongs to exactly one namespace (but
  can be moved from one to another)
+ Inter-process communication (ipc)
+ UTS - hostname and domain name
+ User ID (user)

## Linux Control Groups

Cgroups limit the resource usage of a process (or group of processes).

## Kernel

`sysctl` is a kernel interface tool. Among other things it  allows to view and
modify kernel settings at runtime.

```shell
# Query kernel parameters
$ sysctl -a | grep <pattern>

# Query specific parameter; sysctl assumes that user is looking for /proc/sys
# directory, thus, "kernel" is a subdirectory within /proc/sys.
$ sysctl kernel/unprivileged_userns_apparmor_policy

# Change the setting
$ sysctl -w kernel/unprivileged_userns_apparmor_policy=0
```

Contents of files within `/proc/sys` are ephemeral, and will not retain after
reboot. `/etc/sysctl.conf` file is a configuration file for `sysctl`, where
persistent values for kernel settings can also be set. `/etc/sysctl.d`
directory contains more files with settings.

## Security

Linux Security Modules (LSM) API implements hooks to all security-critical
points within the kernel. This allows different security modules to be plugged
into the kernel-typically access control frameworks. In most cases only one LSM
module can run at a time (best practice) - more than one can be used, but
nothing tracks which one is denying an action.
+ [AppArmor](#apparmor)
+ SELinux - implements Mandatory Access Control (MAC)
+ Smack - Simplified Mandatory Access Control Kernel
+ TOMOYO - MAC implementation and system analysis

Security scanning:
+ [Tracee](https://github.com/aquasecurity/tracee) - real-time monitoring and
  tracing of system calls and kernel events.

Tools:
+ perf
+ ftrace

### SELinux

Originally developed by NSA with Red Hat being an early partner. At the core is
a set of security rules that determine which processes can access which files,
directories, ports, and other items on the system.

Conceptual quantities:
+ Context - labels to files, processes, ports; SELinux User, Role, Type (most
  commonly used, and Level. Label conventions are `*_u`, `*_r`, `_*t`
  respectively (can see with `ls -Z`, Z option is supported in other tools as
  well, such as `ps axZ`)
+ Rules - access control in terms of contexts, processes, files, etc; rules are
  permissive, as default policy is deny
+ Policies - set of rules that describe system-wide access control

[SELinux User's and Administrator's Guide](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/selinux_users_and_administrators_guide/index).

Enforcement modes are selected and explained in either at
`/etc/sysconfig/selinux` (or linked from there). `getenforce` and `setenforece`
commends get and set enforcement mode respectively. `sestatus` utility can display the
current mode and policy.
+ Enforcing - all rules are enforced, with some violation also being logged.
  Can be switched to Permissive dynamically.
+ Permissive - violations only generate warnings
+ Disabled - SELinux is completely disabled. Entering or leaving this mode can
  only be done via reboot.
    + add `SELINUX=disabled` in the config file (location is specified above);
      default and suggested method
    + set `selinux=0` in the Kernel parameter list

SELinux policies are placed under `/etc/selinux/` directory. Multiple policies
are allowed, but only one can be active; changing policy may require a reboot
and time-consuming re-labeling of filesystem contents. Default policies:
+ targeted - user and init processes are not targeted, while network service
  processes are. Memory restrictions are imposed on all processes.
+ minimum - targeted policy, but applied only to specific processes
+ Multi-Level Security (MLS) - all processes are placed in fine-grained security
  domains with particular policies

Moving or copying files preserves original context. `restorecon -Rv <dir>`
recursively resets the default label.

### Seccomp

Secure computing mode is a mechanism which restricts access to system call by
processes. The idea is to limit attack vector by allowing processes to enter
only system calls they need.

Check if current kernel supports seccomp:
```shell
# Looks for CONFIG_SECCOMP=y
$ grep -i seccomp /boot/config-$(uname -r)
```

Modes:
```shell
# Get seccomp mode for a process
grep Seccomp /proc/<pid>/status
```
+ 0 - disabled
+ 1 - strict (only read, write, exit and sigreturn are allowed)
+ 2 - filtering (based on custom profile)

Default deny with a whitelist:
```json
{
    "defaultAction: "SCMP_ACT_ERRNO",
    "architectures": ["SCMP_ARCH_x86_64"],
    "syscalls: [
        {
            "names": [
                "<syscall-1>",
                "<syscall-2>",
            ],
            "action": "SCMP_ACT_AllOW"
        }
    ]
}
```

### Capabilities

Since kernel version 2.2 processes can be assigned specific privileged
capabilities. Prior to this processes used to be segragated into privileged
(can do anything) and unprivileged ones.

[Docs](https://man7.org/linux/man-pages/man7/capabilities.7.html).

```shell
# Check capabilities that are needed
$ getcap <path_to_program>

# Check capabilities of a process
getpcaps <pid>
```

syslog - /var/log/syslog
ls -l /proc/<pid>/exe # use your ID instead


getfacl, setfacl
https://www.geeksforgeeks.org/linux-unix/linux-setfacl-command-with-example/, https://man7.org/linux/man-pages/man5/acl.5.html

comm - select or reject lines common in 2 files
https://www.geeksforgeeks.org/linux-unix/run-levels-linux/
https://en.wikipedia.org/wiki/Runlevel

sudo timedatectl set-timezone America/New_York
