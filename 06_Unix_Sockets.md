- Assuming `ayase` is the user running ayase-quart and `http` is the user running nginx, make `http` a member of the group `ayase`
	- `sudo usermod -a -G ayase http`
- Restart nginx
	- `sudo systemctl restart nginx`
- Ensure `ayase` cannot create files others can rwx other than root
	- `sudo umask 0007 # as ayase`
	- hmmm hypercorn has a umask option...
- Launch the webserver, [hypercorn](https://hypercorn.readthedocs.io/en/latest/), as `ayase`
	- `hypercorn -w 6 -b unix:/tmp/aq.sock --log-level WARNING --backlog 500 --umask 0007 main:app`
- Set the nginx server config:
```ini
server {
	listen 80 http2;
	server_name aq; # this is where you'd replace "aq" with "www.domain.org domain.org"
        root /var/www/html/ayase-quart/src;
        access_log /var/log/nginx/ayase_quart.access.log;
        error_log /var/log/nginx/ayase_quart.error.log;

	location / {
		proxy_pass http://unix:/tmp/aq.sock;
		# proxy_pass http://127.0.0.1:9001;

		proxy_buffering off;
		proxy_request_buffering off;
		proxy_redirect off;

		client_max_body_size 5M;

		proxy_read_timeout 300;
		proxy_connect_timeout 300;

		proxy_set_header Host $host;
		proxy_set_header X-Real-IP $remote_addr;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_set_header X-Forwarded-Proto $scheme;
	}

	# uncomment to enable HTTPS
        # certbot can take care of all of this

	# listen 443 ssl http2;
	# ssl_certificate /path/to/your/fullchain.pem;
	# ssl_certificate_key /path/to/your/privkey.pem;
	# include /etc/nginx/snippets/ssl-params.conf;
}
```
- Check that the nginx config works
	- `sudo nginx -t`
- Reload nginx with new config
	- `sudo nginx -s reload`