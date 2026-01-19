FROM php:8.1-fpm

COPY php.ini /usr/local/etc/php/

RUN apt update \
    && apt install -y default-mysql-client zlib1g-dev libzip-dev unzip \
    && docker-php-ext-install pdo_mysql zip

# composer
RUN curl -sS https://getcomposer.org/installer | php \
    && mv composer.phar /usr/local/bin/composer \
    && composer self-update

# 作業ディレクトリ(Laravel の実体を置く場所)
WORKDIR /var/www

# 所有権を www-data に揃える
RUN chown -R www-data:www-data /var/www

# www-data 用の HOME を作る
RUN mkdir -p /home/www-data \
    && chown -R 1000:1000 /home/www-data

# HOME を明示
ENV HOME=/home/www-data

# 実行ユーザーを www-data に
USER www-data