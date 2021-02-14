- Login to DSM via SSH.

- make sure nginx configuration files have no error
```
sudo nginx -t
```

- reload nginx
```
sudo synoservicecfg --restart nginx
```