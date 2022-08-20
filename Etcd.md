# Etcd

## Kubernetes maintenance

```shell
# data directory of etcd daemon
$ sudo grep data-dir /etc/kubernetes/manifests/etcd.yaml
```

`/etc/kubernetes/pki/etcd` - directory containing TLS keys and certificates;
needed for TLS connection with `etcdctl`.
```shell
$ cd /etc/kubenetes/pki/etcd
$ echo * # since etcd image could be minimized and don't have ls, find, etc
```

```shell
# kubernetes connection
$ kubectl -n kube-system exec -it <etcd_container_name> -- sh \
	-c "ETCDCTL_API=3 \									# Version to use
	ETCDCTL_CACERT=/etc/kubernetes/pki/etcd/ca.crt \	# Pass the certificate authority
	ETCDCTL_CERT=/etc/kubernetes/pki/etcd/server.crt \	# Pass the peer cert and key
	ETCDCTL_KEY=/etc/kubernetes/pki/etcd/server.key \
	etcdctl <command>"									# The command to test the endpoint
```

```shell
# database health
$ etcdctl endpoint health
# list databases part of cluster
# production usually 3 or 5
$ etcdctl member list
$ etcdctl member list -w table

# back up database
# /var/lib/etcd is available from the node as well
$ etcdctl snapshot save /var/lib/etcd/snapshot.db

# on control plane node
$ mkdir $HOME/backup
$ sudo cp /var/lib/etcd/snapshot.db $HOME/backup/snapshot.db-$(date +%m-%d-%y)
$ sudo cp /root/kubeadm-config.yaml $HOME/backup/
$ sudo cp -r /etc/kubernetes/pki/etcd $HOME/backup/
```
