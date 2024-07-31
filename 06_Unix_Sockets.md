- Assuming `ayase` is the user running ayase-quart and `http` is the user running nginx, make `http` a member of the group `ayase`
	- `sudo usermod -a -G ayase http`
- Restart nginx
	- `sudo systemctl restart nginx`
- Ensure `ayase` cannot create files others can rwx other than root
	- `sudo umask 0007 # as ayase`
	- hmmm hypercorn has a umask option...
- Launch the webserver, [hypercorn](https://hypercorn.readthedocs.io/en/latest/), as `ayase`
	- `hypercorn -w 6 -b 127.0.0.1:9001 --log-level WARNING --backlog 500 --umask 0007 main:app`
- Set the nginx server config:

```nginx
server {
    listen 80;
    server_name _; # this is where you'd replace "aq" with "www.domain.org domain.org"
    root /path/to/ayase-quart/src;
    access_log /var/log/nginx/ayase_quart.access.log;
    error_log /var/log/nginx/ayase_quart.error.log;

    location / {
        proxy_pass http://127.0.0.1:9001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
- Check that the nginx config works
	- `sudo nginx -t`
- Reload nginx with new config
	- `sudo nginx -s reload`