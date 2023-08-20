https://docs.djangoproject.com/en/4.2/howto/deployment/wsgi/modwsgi/#serving-files

## SSL

https://certbot.eff.org/instructions?ws=apache&os=ubuntufocal

- ⚠️ Make sure to comment out the line with `WSGIDaemonProcess` in your existing Apache2 config (`/etc/apache2/sites-enabled/000-default.conf`) before running certbot and then uncomment it in the Let's Encrypt HTTPS config file (`/etc/apache2/sites-enabled/000-default-le-ssl.conf`).