## 豆腐対応
### font install
```
$ sudo apt install fonts-ipafont
$ rm -rf ~/.cache/matplotlib/
```

### on Jupyter lab
```
import matplotlib.pyplot as plt
plt.rcParams['font.family'] = 'IPAMincho'
```