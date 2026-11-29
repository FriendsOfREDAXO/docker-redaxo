# REDAXO + Mailpit + msmtp

PHP's `mail()` is routed through [msmtp](https://marlam.de/msmtp/) to [Mailpit](https://mailpit.axllent.org/), which catches all outgoing mails instead of delivering them.

1. Place `docker-compose.yml` and the `docker/` folder in your project root.
2. Run `docker compose up -d --build` to fire up Docker.
3. Access REDAXO in your browser at [http://localhost](http://localhost)
4. Access Mailpit in your browser at [http://localhost:8025](http://localhost:8025)

In REDAXO's PHPMailer settings (`phpmailer` addon), use the default mailer type `mail`.
