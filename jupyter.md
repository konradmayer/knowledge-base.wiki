### remote jupyter
https://benjlindsay.com/posts/running-jupyter-lab-remotely#commands


### list active servers
Eg. good to find port number again after reconnecting to a server where jupyter was running using `nohup` or disowned (`strg+z; bg; disown -h`)

```
jupyter lab list
#or
jupyter notebook list
```