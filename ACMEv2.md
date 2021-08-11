# How to get HTTPS certificates for your camera

Create an ACME account:

```console
$ uacme -v new
```

then issue a certificate for your domain by doing

```console
$ uacme -v -h /usr/share/uacme/uacme.sh issue www.your.domain.com
```

If everything goes well uacme asks you to set up a challenge, for example

```
uacme: challenge=http-01 ident=www.your.domain.com token=kZjqYgAss_sl4XXDfFq-jeQV1_lqsE76v2BoCGegFk4
key_auth=kZjqYgAss_sl4XXDfFq-jeQV1_lqsE76v2BoCGegFk4.2evcXalKLhAybRuxxE-HkSUihdzQ7ZDAKA9EZYrTXwU
```

Then restart majestic and test access to https://www.your.domain.com