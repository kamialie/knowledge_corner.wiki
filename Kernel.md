# Linux kernel

## Modules

Kernel modules is a way to extend kernel's capabilities by dynamically loading
modules, e.g. working with a GPU or other hardware.
```shell
# List currently loaded kernel modules
$ lsmod
```

`/etc/modprobe.d/blacklist.conf` (file name can be different, but extension has
to be `.conf`) contains a list of modules that should be restricted from
loading, e.g. for security purposes. Restart system after updating this file.
```
blacklist sctp
```

## strace

Tracing system calls made by applications.

```shell
$ strace <command>
$ strace touch new.txt
# Output include absolute path to the binary, arguments passed to it,
# environment variables inherited and status code
# execve ("/usr/bin/touch", ["touch", "new.txt"], 0x123abc /* 23 vars */) = 0

# Continuously monitor running process
$ strace -o <pid>

# Get a summary of all system calls made by a program
$ strace -c <command>

strace -p 19890 -f -cw # use your PID # -f is important

# run for a bit, then abort with Ctrl+C
# we should see a nice list of all syscalls.
```

strace -f -e sendmsg,recvmsg,connect -v dig wikipedia.org 2>&1 | grep -E "connect|recvmsg" > msg.txt

# Security scanning tools

[Tracee](https://github.com/aquasecurity/tracee) - real-time monitoring and
tracing of system calls and kernel events.

The following directories need to be mounted, if Tracee runs as a
container:
+ `/tmp/tracee` - default workspace location, mount to persist eBPF programs
  for later executions
+ `/lib/modules` - kernel headers
+ `/usr/src` - kernel headers
