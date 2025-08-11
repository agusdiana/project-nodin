FROM php:8.2-fpm

# Install dependency system + PostgreSQL driver
RUN apt-get update && apt-get install -y \
    curl \
    unzip \
    git \
    zip \
    libpq-dev \
    pkg-config \
    && docker-php-ext-install pdo pdo_pgsql

# Install Composer
RUN curl -sS https://getcomposer.org/installer -o composer-setup.php \
    && php composer-setup.php \
    && mv composer.phar /usr/local/bin/composer \
    && rm composer-setup.php

WORKDIR /var/www
