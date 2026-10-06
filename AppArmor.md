### AppArmor

A Linux Security Module (LSM) that provides granular access control for
programs. Runs on Debian (Ubuntu) and SUSE systems. Often viewed as a less
complete and simpler alternative to SELinux. Supplements traditional UNIX
Discretionary Access Control (DAC) model by providing Mandatory Access Control
(MAC).

Includes a learning mode, in which violations of the profile are logged, but
not prevented. This log file can be turned into a new profile based on
program's typical behavior.

```shell
# Check if AppArmor is installed and enabled on the node - should be Y
$ cat /sys/module/apparmor/parameters/enabled

# Check loaded modules
$ cat /sys/kernel/security/apparmor/profiles
```

## Profile

An AppArmor profile is a set of rules that define what a program
can do. Profile below denies writing data to disk:
```
#include <tunables/global>
profile k8s-deny-write flags=(attach_disconnected) {
    #include <abstractions/base>
    file,
    # Deny all file writes
    deny /** w,
}
```

AppArmor profiles are loaded at a server level and activated in one of the
following modes:
+ complain - simply generate a report on what the program is doing; useful to
  find out normal operations of a program 
+ enforce - actively prevent the program from doing anything that profile
  doesn't allow

AppArmor automatically loads (on server restart) profiles located at
`/etc/apparmor.d/` directory.

Profiles can be created conveniently using tools provided by AppArmor (install
`apparmor-utils` package on Ubuntu).
```shell
# Run the program itself in a different session
$ aa-geprof <path-to-program>
# Enter S to scan system logs - the tool will then prompt with series of
# questions. (I)nherit - allow the action.
# Profile will be stored under default AppArmor profiles directory (see above)
# and immediately enforced.
```

## Utils

Most commands have short, e.g. `enforce`, and long names, e.g. `aa-enforce`.
```shell
# Check status
$ apparmor_status
# Summary for log messages
$ apparmor_notify

# Load AppArmor profile; by default enforce mode is applied, add -C for
# complain mode. No output means success.
$ apparmor_parser <path_to_profile>
# Disable a profile
$ apparmor_parser -R <path_to_profile>
$ ln -s <path_to_profile> /etc/apparmor.d/disable/

# List pre-installed profiles
$ apparmor_profiles
# Enforce profile
$ enforce
# Set profile to complain mode
$ complain

# Help set up a basic profile
$ easyprof
# Prompt the running of the program in a different terminal, send a starting
# mark to the system log - Scan feature can parse the log on the go and add to
# the profile. With Finish command the complain mode profile goes into enforce
# mode.
$ genprof /usr/bin/kubectl
# Scan log files and, if AppArmor events have been recorded that are not
# covered by existing profiles, suggest how to take into account, and if
# approved, modify and reload
$ logprof
```

# Resources

+ [Bane](https://github.com/genuinetools/bane) - automatic AppArmor profile
generator for docker containers.
