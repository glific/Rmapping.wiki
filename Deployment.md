Welcome to the Remapping wiki!
Deploy code
```
1. ssh -i "~/.ssh/rb_services.pem" [ubuntu@ec2-3-7-74-91.ap-south-1.compute.amazonaws.com](mailto:ubuntu@ec2-3-7-74-91.ap-south-1.compute.amazonaws.com)
2. sudo su
3. cd /srv/shiny-server/glific
4. git pull

```

Intall new packages
```
: > R
: >  install.packages(“package name”)
```

Check logs:
```
> cd /var/log/shiny-server
> vim YOUR LOG FILE
```