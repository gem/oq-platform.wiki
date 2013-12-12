```nginx
server {
	listen   80; ## listen for ipv4; this line is default and implied

	server_name _;

	location / {
		uwsgi_pass  unix:///tmp/geonode.sock;
		include     uwsgi_params;
	}

	location /geoserver {
		proxy_pass http://127.0.0.1:8080;
		proxy_set_header   Host              $host;
		proxy_set_header   X-Real-IP         $remote_addr;
		proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
		proxy_set_header   X-Forwarded-Proto $scheme;
	}

	location /media/  {
		alias /home/openquake/oq-platform/openquakeplatform/openquakeplatform/uploaded/;
	}

	location  /static/ {
		alias /home/openquake/oq-platform/openquakeplatform/openquakeplatform/static_root/;
	}

	error_page 500 502 503 504 /50x.html;
	location = /50x.html {
		root /usr/share/nginx/www;
	}

	location ~ /\.ht {
		deny all;
	}
}

server {
	listen   8800; ## listen for ipv4; this line is default and implied

	server_name _;
	
	location / {

        proxy_pass http://oq-engine-server:8800;
        proxy_set_header   Host              $host:8800;
	}

	error_page 500 502 503 504 /50x.html;
	location = /50x.html {
		root /usr/share/nginx/www;
	}

	location ~ /\.ht {
		deny all;
	}
}
```