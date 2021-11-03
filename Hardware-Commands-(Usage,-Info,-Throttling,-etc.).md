### Statistics

- Check CPU clock speed

```
watch -n 0 "lscpu | grep 'MHz'"
```

- Check CPU utilization

```
top
htop
```

- Check CPU wattage

```
sudo powertop
```

- Check GPU usage (all)

```
nvidia-smi
```

- Check disk space usage

```
df -h <dir>
```

- Check disk usage

```
sudo iotop  # sudo apt install iotop
```

### Info

- Check disk info

```
sudo lshw -class disk  
```

### Throttling

- Throttle CPU clock speed

```
for i in $( seq 0 19 ); do
	sudo cpufreq-set --cpu $i --max 4GHz  # max 4GHz
done
```

- Throttle GPU Wattage

```
sudo nvidia-smi -i 0 -pl 200  # max 200 watts
sudo nvidia-smi -i 1 -pl 200
```