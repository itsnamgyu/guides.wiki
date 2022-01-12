```
sudo apt install lsof -y -qq
sudo lsof -n -i :8888 | egrep LISTEN
```