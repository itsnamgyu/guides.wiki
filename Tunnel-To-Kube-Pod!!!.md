Install ssh server in Kube pod

```sh
apt update
apt install openssl-server
service ssh start  # or systemctl start ssh
```

Tunnel!!!

```sh
kubectl port-forward pod/podname publicport:22 otherport:otherport ... --address 0.0.0.0
```

### Etc

Get internal IP of Kube pod.

```sh
kubectl get pods -o wide
```