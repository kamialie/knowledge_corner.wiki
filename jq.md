# jq

```shell
# Filter lines based on 2 conditions
$ jq 'select(.verb=="delete" and .objectRef.resource=="secrets")' /var/log/kubernetes/audit.log
```

# Resources

+ [Website](https://jqlang.org/)
+ [Manual](https://jqlang.org/manual/)
+ [Tutorial](https://jqlang.org/tutorial/)
