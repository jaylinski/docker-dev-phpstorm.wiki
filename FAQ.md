## How to setup Piwik with PHP 5.6 and MySQL 5.6

> Tested with Piwik 2.15.1

In your `php56` `Dockerfile`, add the following code:
```
COPY php.ini /usr/local/etc/php/

# Install modules
RUN apt-get update && apt-get install -y \
        libfreetype6-dev \
        libjpeg62-turbo-dev \
        libmcrypt-dev \
        libpng12-dev \
    && docker-php-ext-install iconv mcrypt \
    && docker-php-ext-configure gd --with-freetype-dir=/usr/include/ --with-jpeg-dir=/usr/include/ \
    && docker-php-ext-install gd \
    && docker-php-ext-install mbstring \
    && docker-php-ext-install pdo pdo_mysql

CMD ["php-fpm"]
```
Create a `php.ini` file in your `php56` folder and insert the line `always_populate_raw_post_data=-1`.

Rebuild your container, you now have installed all requirements to run Piwik within your docker setup.

When running the Piwik installer, simply insert `mysql56` as your database host. The mysql `root` password can be found in the `docker-compose.yml` file.

## How can I see error logs from PHP?

In your `php70` `Dockerfile`, add the following code:
```
COPY php.ini /usr/local/etc/php/
```

Create a `php.ini` file in your `php70` folder and insert these settings:

```
error_reporting = E_ALL
display_errors = On
log_errors = On
error_log = "/dev/stderr"
```
Rebuild your container and tail the logs with `docker-compose logs -f php70`.