# 1. Copy Font Files

On macOS

```
~/Library/Fonts/
```

On Linux
```
/usr/share/fonts/truetype
```

# 2. Remove mpl cache

```
~/.cache/matplotlib
~/.cache/matplotlib/fontlist-v330.json
```

# 3. Set default font

```python
plt.rcParams.update({'font.family':'Times New Roman'})
```