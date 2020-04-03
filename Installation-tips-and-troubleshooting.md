## Timezone warning

If ''testinstall.php' gives a warning about that the timezone should be set, or next warning is shown:

```text
Warning: strftime() [function.strftime]: It is not safe to rely on the system's timezone settings. You are *required* to use the date.timezone setting or the date_default_timezone_set() function. 
```

Then do the following. Lookfirst at what PHP.INI is used by your PHP - it depends on your own system, further edit file and search "date.timezone" in this file.

Probably there is a semicolon in front meaning it is commented out. Remove the semicolon road, and make sure it is as follows:

```ini
   date.timezone="Europe/Amsterdam"
```
Now save PHP.ini and the warning should be gone.

## Using a seperate SSL proxy

Normally spotweb detects if it's running under SSL (server) except when a reverse proxy, like NGINX, is used for implementing redirection from https to http.

Best solution for this is to include an extra header in the proxy configuration : X-SSL 
Example: 

```
proxy_set_header X-SSL 'on';
```

Spotweb will detect that header and will prefix all url references with HTTPS.

On synology NAS you can set the header as follows:

![](https://i.postimg.cc/8cGGBbzj/Knipsel.png) 


As alternative you can create an ownsettings.php in the spotweb root and set ssloverride to true :

```text
<?php
   $settings['ssloverride'] = true;
?>
```

But then you cannot access spotweb without SSL anymore.

## Selinux on centos (rhel 7)

To get spotweb working with selinux, you need to execute following commands : 

```
chcon -t httpd_sys_rw_content_t /var/www/html/spotweb/cache -R
setsebool httpd_can_network_connect=1
```

## Using a different path on the proxy

Normally spotweb detects if it's running under a specific path except when a reverse proxy, like NGINX, is used for implementing redirection under a different path.

Best solution for this is to include an extra header in the proxy configuration : X-Forwarded-Uri
 
Example NGINX: 
```
proxy_set_header X-Forwarded-Uri /spotweb;
```