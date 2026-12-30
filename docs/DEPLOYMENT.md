# Deployment

`aureka.space` is not a website of its own yet: `aureka.space` and
`www.aureka.space` redirect to `https://aureka.at/products/space`.

This guide is independent of the server. What is specific to the servers of
Aureka Systems is documented in their internal infrastructure repository.

## Redirect

Any web server can answer the redirect. With Caddy:

```caddyfile
aureka.space, www.aureka.space {
	redir https://aureka.at/products/space temporary
}
```

The redirect is deliberately temporary (302), not permanent (301): browsers
cache a 301 indefinitely, so visitors would keep landing on `aureka.at` even
after the real site launches.

Point the A and AAAA records of both names to the server. A redirect over HTTPS
needs a certificate too; Caddy obtains it itself. Then check both names:

```bash
curl -I https://aureka.space/
curl -I https://www.aureka.space/
```

Expected: status 302 with `location: https://aureka.at/products/space`.

## Launching the real site

Replace the redirect with the real site. For a static site in a container behind
a reverse proxy, deployed through GitHub releases, follow the
[deployment guide of aureka.at](https://github.com/aureka-systems/aureka.at/blob/main/docs/DEPLOYMENT.md).
