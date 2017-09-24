Sometimes it's required to call the PHP interpreter explicitly (Multiple PHP-Versions):
```Bash
php5 scripts/acme-dns-inwx --delete "yourdomain.de"
php7.0 scripts/acme-dns-inwx --delete "yourdomain.de"
```
You can also change the shebang of the executable.