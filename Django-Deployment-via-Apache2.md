# Apache2 Deployment

https://docs.djangoproject.com/en/4.2/howto/deployment/wsgi/modwsgi/#serving-files

### Requirements

```
sudo apt install -y apache2
sudo apt install -y apache2-dev
pip install mod_wsgi
```

### Permissions

- `chown www-data:www-data` on media directory and files
- `chmod a+x` on parent directory
- `chown www-data` on project directory and db.sqlite3

### Apache Config

```
<VirtualHost *:80>
	ServerName osi.kaist.ac.kr

	# Alias /robots.txt /path/to/mysite.com/static/robots.txt
	# Alias /favicon.ico /path/to/mysite.com/static/favicon.ico

	Alias /static/ /var/www/SITE.COM/static/
	Alias /media/ /var/www/SITE.COM/media/

	<Directory /var/www/SITE.COM/static>
	Require all granted
	</Directory>

	<Directory /var/www/SITE.COM/media>
	Require all granted
	</Directory>

	<Directory /home/ubuntu/SITE.COM>
	<Files wsgi.py>
	Require all granted
	</Files>
	</Directory>

	LoadModule wsgi_module /home/ubuntu/SITE.COM/venv/lib/python3.10/site-packages/mod_wsgi/server/mod_wsgi-py310.cpython-310-x86_64-linux-gnu.so

	WSGIDaemonProcess SITE.COM processes=2 threads=15 display-name=%{GROUP} python-path=/home/ubuntu/SITE.COM python-home=/home/ubuntu/SITE.COM/venv
	WSGIProcessGroup SITE.COM
	WSGIApplicationGroup %{GLOBAL}

	WSGIScriptAlias / /home/ubuntu/SITE.COM/SITE/wsgi.py
</VirtualHost>
```

# SSL

https://certbot.eff.org/instructions?ws=apache&os=ubuntufocal

- ⚠️ Make sure to comment out the line with `WSGIDaemonProcess` in your existing Apache2 config (`/etc/apache2/sites-enabled/000-default.conf`) before running certbot and then uncomment it in the Let's Encrypt HTTPS config file (`/etc/apache2/sites-enabled/000-default-le-ssl.conf`).