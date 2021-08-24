# CLI tools

`stress` can be used to imitate high load. `nproc` 

```shell
# Returns number of available CPUs.
$ nproc

$ stress --cpu 1 --timeout 120

# Imitate high load on memory, each worker alocated 256 MB of memory
$ stress --vm 5 --timeout 180
```

# grep

+ `--context=number` - show surrounding lines
+ `-R` - recursive inside directory

	```shell
	$ grep -R pattern .
	```
+ `--color` to hightlight matches, `--color=always` to pass colorized output
through pipe

# journalctl

```shell
# output logs of a service started by systemd, -f to follow output
$ journalctl -u service_name -f
```
