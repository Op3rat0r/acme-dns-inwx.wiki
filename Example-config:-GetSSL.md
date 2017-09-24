Default location for GetSSL's config file: `~/.getssl/getssl.cfg`

Required minimal configuration to use this script:

```Bash
VALIDATE_VIA_DNS="true"
DNS_ADD_COMMAND="$HOME/acme-dns-inwx/scripts/acme-dns-inwx --add"
DNS_DEL_COMMAND="$HOME/acme-dns-inwx/scripts/acme-dns-inwx --del"
```

Recommended, but not required:
```Bash
CHECK_ALL_AUTH_DNS="true"
#AUTH_DNS_SERVER="ns.domrobot.com"

DNS_WAIT=10
DNS_EXTRA_WAIT=60
```