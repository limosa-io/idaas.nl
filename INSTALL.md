
# INSTALL

This installation documentation is nothing more than a raw sketch.

* nginx
* PHP 8.4.28 or later in the 8.4 series
* redis
* postgres / citus

## Postgres

Create a database with a user and update `.env`. 

~~~
CREATE DATABASE forge;
CREATE USER youruser WITH ENCRYPTED PASSWORD 'yourpass';
GRANT ALL PRIVILEGES ON DATABASE yourdbname TO youruser;
~~~

In case docker-compose is used: it stores pgdata in `~/.pgdata`.

## Redis

Set max memory limit. Choose volatile-lru 

* Redis max_memory met migrate instellen?? Zorgen voor juiste remove strategy.

## Nginx

Use "hash" directive for upstreams in nginx to set-up sticky loadbalancer. 
Hash on authorization-header, and x-authchain (or what it's called) header.

## Mailgun

Create a mailgun account.

## S3

Create a proper S3 account.

## OpenWhisk

Create an openwhisk IBM account

## DNS

Ensure you can resolve the domains. For development, route all *.tst traffic to the same ip.

On Ubuntu, do something like this: `https://stackoverflow.com/questions/49998099/dns-not-working-within-docker-containers-when-host-uses-dnsmasq-and-googles-dns/50001940`.

Or something like this:

https://askubuntu.com/questions/1032450/how-to-add-dnsmasq-and-keep-systemd-resolved-18-04

Or the simpler way => https://computingforgeeks.com/install-and-configure-dnsmasq-on-ubuntu-18-04-lts/

Populate file `/etc/NetworkManager/dnsmasq.d/tst` with the following.

~~~
address=/.tst/127.0.0.1
~~~

And  `/etc/NetworkManager/dnsmasq.d/docker-bridge.conf` with the following.

~~~
listen-address=172.17.0.1
~~~

~~~
sudo service network-manager restart
~~~

## Max file descriptiors

~~~
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
~~~

## Updating PHP for an existing Compose demo

The web and migration containers share `docker/php/Dockerfile`. Rebuild both
with the latest PHP 8.4 image. The build rejects versions before 8.4.28.
See the [PHP release notes](https://www.php.net/ChangeLog-8.php#8.4.28).

Run these commands from the repository root with the same Compose project
and environment as the running demo. The web service will be briefly unavailable.
The migration service also seeds demo accounts, so leave it stopped during
a runtime-only update.

~~~sh
docker compose build --pull php-fpm php-fpm-migrate
docker compose stop php-fpm
docker compose run --rm --no-deps -w /var/www php-fpm composer install --no-interaction
docker compose up -d --no-deps --force-recreate php-fpm
docker compose restart nginx
docker compose exec php-fpm php-fpm -v
docker compose exec -w /var/www php-fpm composer check-platform-reqs
~~~

Verify that FPM reports PHP 8.4.28 or later in the 8.4 series and that all
platform checks pass. The Kubernetes example uses a separate local image
(`idaas_nl`). Rebuilding Compose services does not update that image or
any remote deployments.

## Native installation

Use matching PHP 8.4 CLI, FPM, SQLite, BCMath and YAML packages. Run
`composer install` and `composer check-platform-reqs` before continuing.

## Finish installation

~~~
cd frontend
npm install
npm run build
cd ..
php artisan migrate
php artisan tenant:master master arietimmerman@gmail.com
php artisan config:cache
php artisan route:cache
php artisan view:cache
~~~




