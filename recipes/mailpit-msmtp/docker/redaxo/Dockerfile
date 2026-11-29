FROM friendsofredaxo/redaxo:5

# install msmtp, a lightweight SMTP client that forwards mails from PHP's `mail()` to Mailpit
RUN set -eux; \
  apt-get update; \
  apt-get install -y --quiet --no-install-recommends msmtp; \
  rm -rf /var/lib/apt/lists/*

# copy custom configs
COPY msmtprc /etc/msmtprc
COPY mail.ini /usr/local/etc/php/conf.d/mail.ini
