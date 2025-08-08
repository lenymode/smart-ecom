FROM php:8.4-fpm

WORKDIR /var/www/html

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git curl unzip zip \
    libzip-dev libpng-dev libonig-dev libxml2-dev \
    libjpeg-dev libfreetype6-dev \
    supervisor nginx

# Install PHP extensions
RUN docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install pdo pdo_mysql mbstring zip bcmath gd

# Updated paths
COPY .docker/php.ini /usr/local/etc/php/php.ini
COPY .docker/supervisord.conf /etc/supervisord.conf
COPY .docker/nginx.conf /etc/nginx/nginx.conf

# Copy Laravel code
COPY ../ /var/www/html

# Set permissions
RUN chown -R www-data:www-data /var/www/html \
    && chmod -R 755 /var/www/html/storage /var/www/html/bootstrap/cache

EXPOSE 9000 80

CMD ["/usr/bin/supervisord", "-c", "/etc/supervisord.conf"]
