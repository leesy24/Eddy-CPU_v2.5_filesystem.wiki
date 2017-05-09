lftp

```
lftp -u eddy,99999999 -e "cd /tmp;put hello_world;chmod -v +x hello_world;exit" 192.168.0.223
```