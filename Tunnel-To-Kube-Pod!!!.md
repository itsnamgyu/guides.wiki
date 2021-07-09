Get internal IP of Kube pod

```sh
kubectl get pods -o wide
```

Install ssh server in Kube pod

```sh
apt update
apt install openssl-server
service ssh start  # or systemctl start ssh
```

Tunnel!!!

```sh
ssh user@kubeip -L 0.0.0.0:publicport:localhost:22
```