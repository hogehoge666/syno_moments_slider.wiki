When Nginx is reloaded, DSM overwrites Nginx configuration and deletes any changes you made.
There are few files DSM doesn't overwrite/delete.  
"/etc/nginx/scgi_params" is one of them.
Adding new directives to this file can change the Nginx behavior.
