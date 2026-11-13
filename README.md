# HTTPS and TLS Basics Reference

HTTPS is HTTP carried over an encrypted, authenticated connection, provided by TLS. It does two things: it encrypts the traffic between the browser and the server so others on the network cannot read or tamper with it, and it proves the server is who it claims to be, through a certificate. Modern sites are expected to use HTTPS everywhere, redirect insecure requests to it, and avoid mixing insecure content into secure pages. This reference explains how it works and how to keep it healthy.

## What is inside

- [01-what-https-and-tls-are.md](01-what-https-and-tls-are.md) what the encryption and authentication give you
- [02-certificates-and-how-trust-works.md](02-certificates-and-how-trust-works.md) how a browser decides to trust a server
- [03-hsts-and-forcing-https.md](03-hsts-and-forcing-https.md) making HTTPS the only option
- [04-mixed-content.md](04-mixed-content.md) why one insecure resource undermines a secure page
- [05-keeping-it-healthy.md](05-keeping-it-healthy.md) renewal, configuration, and ongoing checks

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).

## License

MIT. Copyright (c) 2026 RBL Industries LLC.
