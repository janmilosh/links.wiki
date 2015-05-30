Create Ubuntu droplet.

[Set up ssh keys for droplet](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2)

[Set up Flask/Gunicorn/Ubuntu on Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-14-04)

[Set up ssh keys on Github](https://help.github.com/articles/generating-ssh-keys/#step-4-add-your-ssh-key-to-your-account). Note that you can't pbcopy on the remote server.

Clone project into remote server via ssh.

https://segment.com/blog/2014-04-03-server-sent-events-the-simplest-realtime-browser-spec/

http://stackoverflow.com/questions/13672743/eventsource-server-sent-events-through-nginx

[A module for nginx](http://stackoverflow.com/questions/13672743/eventsource-server-sent-events-through-nginx)

```
# pip install requirements.txt
```

```
jan@sse-test:~$ cd /var
jan@sse-test:/var$ cd log
jan@sse-test:/var/log$ cd nginx
-bash: cd: nginx: Permission denied
jan@sse-test:/var/log$ sudo cat nginx/error.log
2015/05/25 14:17:38 [emerg] 16200#0: directive "proxy_http_version" is not terminated by ";" in /etc/nginx/sites-enabled/sse_test:5
```

[nginx docs for config](http://nginx.org/en/docs/http/ngx_http_proxy_module.html)

[How to Deploy Python WSGI Apps Using Gunicorn HTTP Server Behind Nginx](https://www.digitalocean.com/community/tutorials/how-to-deploy-python-wsgi-apps-using-gunicorn-http-server-behind-nginx)

[Run Flask application with Nginx and Gunicorn: Stack Overflow](http://stackoverflow.com/questions/26939846/run-flask-application-with-nginx-and-gunicorn)

[Managing Gunicorn Processes With Supervisor](http://www.onurguzel.com/managing-gunicorn-processes-with-supervisor/)

[Why wsgi won't work for streaming](https://code.google.com/p/gevent/issues/detail?id=4)

[Why Nginx: in Gunicorn docs](http://gunicorn.org/#deployment)

[Comparison of web servers for Python](https://www.digitalocean.com/community/tutorials/a-comparison-of-web-servers-for-python-based-web-applications)