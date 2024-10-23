                            <p>
                                <b>This is a guide for Debian 11 or Debian 12!</b>
                                <br /><br />
                                Log in to Putty and connect to your server!
                                <br /><br />
                                Now enter the following commands:
                                <br /><br />
                                1. <code class="btn-dark">apt-get install nano curl unzip ca-certificates apt-transport-https lsb-release gnupg apache2 -y && wget -q https://packages.sury.org/php/apt.gpg -O- | apt-key add - && echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | tee /etc/apt/sources.list.d/php.list</code>
                                <br /><br />
                                2. <code class="btn-dark">apt-get update && apt-get install php8.2 php8.2-cli php8.2-common php8.2-curl php8.2-gd php8.2-intl php8.2-mbstring php8.2-mysql php8.2-opcache php8.2-readline php8.2-xml php8.2-xsl php8.2-zip php8.2-bz2 libapache2-mod-php8.2 -y</code>
                                <br /><br />
                                3. <code class="btn-dark">apt install mariadb-server mariadb-client -y && mysql_secure_installation</code>
                                <br /><br />
                                4. <code class="btn-dark">cd /usr/share && wget https://www.phpmyadmin.net/downloads/phpMyAdmin-latest-all-languages.zip -O phpmyadmin.zip && unzip phpmyadmin.zip && rm phpmyadmin.zip && mv phpMyAdmin-*-all-languages phpmyadmin && chmod -R 0755 phpmyadmin</code>
                                <br /><br />
                                5. <code class="btn-dark">a2enconf phpmyadmin && systemctl reload apache2 && mkdir /usr/share/phpmyadmin/tmp/ && chown -R www-data:www-data /usr/share/phpmyadmin/tmp/</code>
                                <br /><br />
                                6. <code class="btn-dark">a2ensite ucp.your_domain.conf</code>
                                <br /><br />
                                7. <code class="btn-dark">a2enmod rewrite && a2enmod actions && a2enmod headers</code>
                                <br /><br />
                                8. <code class="btn-dark">systemctl reload apache2 && systemctl restart apache2</code>
                                <br /><br />
                                9. <code class="btn-dark">apt install certbot python3-certbot-apache && certbot --apache -d ucp.your_domain.de</code>
                            </p>
