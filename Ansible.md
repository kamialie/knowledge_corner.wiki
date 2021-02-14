# Contents

+ [ad-hoc command](#ad-hoc)
+ [Playbook](#playbok)
	+ [Role](#role)
+ [Inventory](#inventory)
+ [Secret](#secret)
+ [Help](#help)

# ad-hoc

Some modules support `--diff` and `--check` flags. `--diff` flags also shows the
differences being made in `git diff` format. `--check` runs the command in dry
mode, thus showing what will happen, if you actually run the command. Two flags
together would output complete info on changes that will apply.

Check connection to hosts:
```shell
$ ansible all -m ping -i inventory
```

Facts about host:
```shell
$ ansible -m setup localhost
```

# Playbook

[docs](https://docs.ansible.com/ansible/latest/user_guide/playbooks_intro.html)

run the playbook:
```shell
$ ansible-playbook playbook.yml
```

Add more verbose output with `--verbose, -v` flag, repeat for more info.

While running plays on local machine add `connection: local` to speed up the
process, as it avoids establishing regular remote connection.

To specify with tasks to run add tags block either on tasks or plays level.
`--skip-tags` and `--tags` command line options are available to specify desired
behavior.

It is also possible to specify which task to start from with `--start-at-task`
option, which takes entire task name (including white spaces) as a parameter.

Some modules support dry run; pass `--check` option to see what ansible would
do on normal run.

`set_fact` module is used to create dynamic variables.

While using non-idempotent modules, like shell module, is it usefull to register
the state to make later decisions. Fe, grep module can be used to capture
desired output and register its return status (need to set `ignore_errors: true`
not to stop at failed grep) that later modules can use.

## hostvars

Output info available on hosts:
```shell
$ ansible all -m debug -i inventory -a "var=hostvars['server1']"
```

## check later

`gather_facts: true/false` for play in playbook

## Role

Initialize role by creating directory with prepared layout:
```shell
$ ansible-galaxy init [ROLE_NAME]
```

+ `defaults` - contains default values for variables that are most likely to be
overwritten by the user of the role
+ `files`
+ `handlers`
+ `meta` - program readable file with meta data about the role: author,
description, licence, galaxy tags (so other ppl can find it), dependacy list,
etc
+ `tasks` - where individual tasks go in the list form; `main.yml` must be
present, while it can include other files too
+ `templates`
+ `vars`

Ansible roles are shared via Github repository, simple create and commit
changes there. To import a role log in to [Ansible
Galaxy](https://galaxy.ansible.com/) via Github credentials and run the
following command:
```shell
$ ansible-galaxy login
$ ansible-galaxy import [USER_NAME] [REPO_NAME]
```

Download ansible role from Ansible Galaxy (default installation path is galaxy
global directory, `~/.ansible/roles`; use `-p` option to specify custom path):
```shell
$ ansible-galaxy install [USER_NAME].[REPO_NAME]
```

### Centralizing roles

Create necessary directory hierarchy:
```shell
$ sudo mkdir -p /etc/ansible/roles
```

Create ansible configuration file, `/etc/ansible/ansible.cfg` (looks like
ansible is checking if it exists?):
```
[defaults]
roles_path=/etc/ansible/roles
```

Now can put full directory name, `[USER].[REPO_NAME]` in playbook to referenice
global roles directory contents.

# Ansible inventory


## Useful commands

+ list declared hosts:

	```shell
	$ ansible-inventory --list
	```

+ output in graph mode with groups and connections:

	```shell
	$ ansible-inventory --graph
	```

+ include variables as well:

	```shell
	$ ansible-inventory --graph --vars
	```

# Secret

The idea is to separate variables' name and value into different files, fe,
`vars` and `vault`. Vars will state the name of the variable and value will
hold the value of the varialbe in `vault` file, which will be ecnrypted later.

`vars`:
```yaml
password: "{{ vault_password }}"
```

`vault`:
```yaml
vault_password: actual_password_value
```

## Commands

```shell
$ ansible-vault encrypt [FILE_NAME] # encrypt existing file
$ ansible-vault edit [FILE_NAME] # edit encrypted file in place
```

# Help

List contents of the available option of the plugin:

```shell
$ ansible-doc --type <plugin> --list
$ ansible-doc -t connections -l
```

[ansible modules](https://docs.ansible.com/ansible/latest/modules/modules_by_category.html)
