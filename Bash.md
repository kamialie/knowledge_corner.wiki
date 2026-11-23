# Bash

shebang format:
```shell
#! interpeter optional_args
#!/usr/bin/python3

#!/usr/bin/env bash - ask env to find bash (argument) in the PATH
```

Output redirects:
+ `2>` - redirect stderr
+ `<` redirect file into stdin

## Interesting commands

```shell
# expr <math expression>
$ expr 2 + 3
```

## User input

[docs](https://tldp.org/LDP/Bash-Beginners-Guide/html/sect_08_02.html)

```shell
read VARIABLE
echo $VARIABLE
```

## Loops

[bash loop examples](https://www.cyberciti.biz/faq/bash-for-loop/)

### range

`{START..END..INCREMENT}`

# History

Ignore all commands that start with `vault`

```shell
export HISTIGNORE="&:vault*"
```
