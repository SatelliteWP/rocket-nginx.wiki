You have a WordPress website and would like to switch to a Nginx web server. Good!

As you may know, you cannot use a `.htaccess` file in Nginx. The `.htaccess` file only works with Apache.

## Creating a basic Nginx configuration for WordPress

Here is a basic configuration to run your WordPress website with Nginx with HTTP:

    # WordPress website: mysite.com and www.mysite.com
    server {
        listen 80;
        server_name mysite.com www.mysite.com;

        # Logs (access et errors)
        access_log /home/mysite.com/logs/nginx/access-https.log;
        error_log /home/mysite.com/logs/nginx/error-https.log;

        # Root folder
        root /home/mysite.com/www;

        # Default file
        index index.php;

        location / {
            try_files $uri $uri/ /index.php?$args;
        }

        # Add a slash at the end of request */wp-admin
        rewrite /wp-admin$ $scheme://$host$uri/ permanent;
        
        # Deny files starting with a . (dot)
        location ~ /\. {
            deny all;
        }

        # Ajout de fichiers pour WordPress
        include wordpress/wp-restrictions.conf;
        include rocket-nginx/rocket-nginx.conf;

        # PHP handling with FPM
        location ~ \.php$ {
            try_files $uri =404;
            fastcgi_pass unix:/var/run/php5-fpm.mysite.com.sock;
            fastcgi_index index.php;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            include fastcgi_params;
        }
    }

## Redirection to www

Let's say you want redirect `mysite.com` to `www.mysite.com`, you will need to edit this line from the Basic Configuration

    server_name mysite.com www.mysite.com;

to

    server_name www.mysite.com;

You will also need to add the following section:

    server {
            listen 80;
            server_name     mysite.com;
            return          301 http://www.mysite.com$request_uri;
    }

Note: you may need to alter your subdomain configuration to make it work.


## Redirection to non-www

Let's say you want redirect `mysite.com` to `www.mysite.com`, you will need to edit this line from the Basic Configuration.

    server_name mysite.com www.mysite.com;

to

    server_name mysite.com;

You will also need to add the following section:

    server {
            listen 80;
            server_name     www.mysite.com;
            return          301 http://mysite.com$request_uri;
    }

Note: you may need to alter your subdomain configuration to make it work.

## Adding SSL support
To de done...