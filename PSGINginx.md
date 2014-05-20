# Nginx Overview
Nginx acts as a proxy to a native running PSGI application. It requires that either plackup, [starman](https://github.com/miyagawa/Starman) or some other [PSGI handler](http://plackperl.org/) is running behind the scenes.

## Plack
1. start plackup  

  ```bash
  $ sudo plackup /opt/cif/bin/cif.psgi --path /api
  HTTP::Server::PSGI: Accepting connections at http://0:5000/
  ```

## Starman
1. start starman

# Configuration
1. configure ``/etc/nginx/sites-enabled/cif.conf``

  ```nginx
  server {
      server_name   myapp.example.com;
      listen 80;
      location /api {
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_pass http://localhost:5000;
      }
  }
  ```
1. restart nginx
1. ping the interface  

  ```bash
  $ curl -w "\n" -X GET 'http://localhost/api/_ping?token=1234'
  {"timestamp":[1400585768,265584]}
  ```
# References
* http://www.matt-peters.com/blog/?p=35