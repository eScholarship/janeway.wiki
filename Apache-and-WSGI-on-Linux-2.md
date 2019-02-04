Create an `apache` directory at the same root where janeway is installed, inside of which the following directories must be placed:
```
conf
htdocs
logs
var
```

Install httpd and mod_wsgi:
```
sudo yum install httpd httpd-devel -y
# virtualenv -p python3 .janewayenv   # Create virtalenv if you haven't already
source ~/.janewayenv/bin/activate
pip3 install mod_wsgi
```

Sticking everything - including virtual host config - into main httpd.conf file:
```
# Modules
LoadModule alias_module           /usr/lib64/httpd/modules/mod_alias.so
LoadModule dir_module             /usr/lib64/httpd/modules/mod_dir.so
LoadModule authz_host_module      /usr/lib64/httpd/modules/mod_authz_host.so
LoadModule log_config_module      /usr/lib64/httpd/modules/mod_log_config.so
LoadModule setenvif_module        /usr/lib64/httpd/modules/mod_setenvif.so
LoadModule headers_module         /usr/lib64/httpd/modules/mod_headers.so
LoadModule authz_core_module      /usr/lib64/httpd/modules/mod_authz_core.so
LoadModule authn_core_module      /usr/lib64/httpd/modules/mod_authn_core.so
LoadModule access_compat_module   /usr/lib64/httpd/modules/mod_access_compat.so
LoadModule socache_shmcb_module   /usr/lib64/httpd/modules/mod_socache_shmcb.so
LoadModule unixd_module           /usr/lib64/httpd/modules/mod_unixd.so
LoadModule rewrite_module         /usr/lib64/httpd/modules/mod_rewrite.so
LoadModule mpm_prefork_module     /usr/lib64/httpd/modules/mod_mpm_prefork.so
LoadModule proxy_module           /usr/lib64/httpd/modules/mod_proxy.so
LoadModule proxy_http_module      /usr/lib64/httpd/modules/mod_proxy_http.so
LoadModule wsgi_module            /apps/eschol/.janewayenv/lib/python3.7/site-packages/mod_wsgi/server/mod_wsgi-py37.cpython-37m-x86_64-linux-gnu.so

# General config
PidFile "/apps/eschol/apache/var/run/httpd.pid"
ServerRoot "${HOME}/apache"
ServerAdmin info@escholarship.org
DocumentRoot "${HOME}/apache/htdocs"
StartServers          5
MinSpareServers       5
MaxSpareServers      10
MaxClients          150
MaxRequestsPerChild   0

# Directory and file config

Define HOST pub-janeway2-dev
DirectoryIndex index.html
Define APACHE_LOG_DIR /apps/eschol/apache/logs

# Prevent .htaccess and .htpasswd files from being viewed by Web clients. 
<FilesMatch "^\.ht">
  Require all denied
</FilesMatch>

Listen ${HOST}.escholarship.org:18880

WSGISocketPrefix /apps/eschol/apache/var/run

<VirtualHost _default_:18880>
        RewriteEngine on
        RewriteOptions Inherit

        Alias /media/ /apps/eschol/janeway/src/media/
        <Directory /apps/eschol/janeway/src/media>
                Require all granted
        </Directory>

        Alias /static/ /apps/eschol/janeway/src/collected-static/
        <Directory /apps/eschol/janeway/src/collected-static>
                Require all granted
        </Directory>

        WSGIScriptAlias / /apps/eschol/janeway/src/core/wsgi.py
        WSGIApplicationGroup %{GLOBAL}
        WSGIDaemonProcess janeway python-home=/apps/eschol/.janewayenv python-path=/apps/eschol/janeway/src
        WSGIProcessGroup janeway

        <Directory /apps/eschol/janeway/src/core/>
                <Files wsgi.py>
                        Require all granted
                </Files>
        </Directory>

        # http://wiki.apache.org/httpd/InternalDummyConnection
        # disable logging of the "(internal dummy connection)" requests.
        # may be skewing traffic reported by logwatch.
        SetEnvIf Remote_Addr "127\.0\.0\.1" loopback
        ErrorLog ${APACHE_LOG_DIR}/janeway_error.log

        # Possible values include: debug, info, notice, warn, error, crit,
        # alert, emerg.
        LogLevel warn
        CustomLog ${APACHE_LOG_DIR}/janeway.log vhost_combined env=!loopback
</VirtualHost>
```