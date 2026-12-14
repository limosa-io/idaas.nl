FROM php:8.4-fpm-alpine

# Reject cached base images older than the November 2026 security release.
RUN php -r 'exit(PHP_VERSION_ID >= 80428 ? 0 : 1);'

COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer

RUN apk add --no-cache $PHPIZE_DEPS linux-headers su-exec postgresql-dev tidyhtml tidyhtml-dev git libpng-dev libjpeg-turbo-dev freetype-dev tar libzip-dev zip && \
    pecl install xdebug && \
    docker-php-ext-enable xdebug && \
    docker-php-ext-install -j"$(nproc)" gd pdo_pgsql tidy exif pcntl bcmath zip

# The import controller uses the native YAML extension.
RUN apk add --no-cache yaml-dev && \
    pecl install yaml && \
    docker-php-ext-enable yaml

# Keep PHP diagnostics out of FastCGI responses.
RUN cp "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini"
ENV XDEBUG_MODE=off
