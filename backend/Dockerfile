
FROM php:8.4-apache

# Enable required PHP extensions
RUN docker-php-ext-install pdo pdo_mysql

# Enable Apache mod_rewrite
RUN a2enmod rewrite

# Set working directory
WORKDIR /app

# Set Symfony default URI
ENV DEFAULT_URI=http://localhost

# Install Composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

# Copy project files
COPY . .

# Install PHP dependencies
RUN composer install --no-scripts

# Set proper permissions
RUN chown -R www-data:www-data /app

EXPOSE 80

CMD ["apache2-foreground"]
ENV JWT_PASSPHRASE=task_manager_dev