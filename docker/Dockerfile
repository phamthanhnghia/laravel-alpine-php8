ARG php_version

FROM php:${php_version}-apache

USER root

# Copy vhost
COPY ./vhost.conf /etc/apache2/sites-available/000-default.conf
RUN a2enmod rewrite

# Cài dependencies hệ thống
RUN apt-get update && apt-get install -y \
    pkg-config \
    build-essential \
    git \
    curl \
    wget \
    cmake \
    libssl-dev \
    zlib1g-dev \
    libpng-dev \
    libjpeg-dev \
    libwebp-dev \
    libfreetype6-dev \
    libzip-dev \
    libsodium-dev \
    zip \
    unzip \
    sudo \
    vim \
    mariadb-client \
    libonig-dev \
    libicu-dev \
    g++ \
    && rm -rf /var/lib/apt/lists/*

# Cài đặt và cấu hình các PHP extension
RUN docker-php-ext-configure gd --with-jpeg --with-freetype --with-webp \
    && docker-php-ext-install \
        gd \
        intl \
        pdo_mysql \
        mbstring \
        exif \
        pcntl \
        bcmath \
        zip \
        sodium

# Cài Redis extension (tùy chọn: dùng PECL cho gọn hơn)
RUN pecl install redis \
    && docker-php-ext-enable redis

# Nếu muốn build thủ công:
# RUN git clone https://github.com/phpredis/phpredis.git \
#     && cd phpredis \
#     && phpize \
#     && ./configure \
#     && make \
#     && make install \
#     && docker-php-ext-enable redis

RUN ldconfig

# Cài Composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

# Tùy chỉnh php.ini
RUN echo "upload_max_filesize = 20M" > /usr/local/etc/php/conf.d/uploads.ini \
    && echo "post_max_size = 20M" >> /usr/local/etc/php/conf.d/uploads.ini

WORKDIR /var/www/html

# Cài đặt Node.js 20 (LTS) hoặc 21 (nếu bạn thực sự muốn)
RUN apt-get update && apt-get install -y ca-certificates curl gnupg \
    && mkdir -p /etc/apt/keyrings \
    && curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg \
    && echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_20.x nodistro main" | tee /etc/apt/sources.list.d/nodesource.list \
    && apt-get update \
    && apt-get install -y nodejs \
    && rm -rf /var/lib/apt/lists/*
