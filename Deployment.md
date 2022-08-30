Welcome to the Remapping wiki!
Deploy code
```sh
1. ssh -i "~/.ssh/rb_services.pem" [ubuntu@ec2-3-7-74-91.ap-south-1.compute.amazonaws.com](mailto:ubuntu@ec2-3-7-74-91.ap-south-1.compute.amazonaws.com)
2. sudo su
3. cd /srv/shiny-server/glific
4. git pull

```

Intall new packages
```sh
: > R
: >  install.packages(“package name”)
```

Check logs:
```sh
> cd /var/log/shiny-server
> vim YOUR LOG FILE
```


Restart Server

```sh
sudo systemctl status shiny-server.service
rstudio-server status
sudo systemctl restart nginx

```