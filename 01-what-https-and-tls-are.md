# What HTTPS and TLS are

HTTPS is the secure version of the protocol browsers use to talk to web servers. The S is for the security layer, provided by TLS, that wraps the ordinary web traffic in encryption and authentication. Plain HTTP sends everything in the clear, so anyone positioned on the network between the user and the server can read it and even alter it. HTTPS closes that exposure by encrypting the traffic and verifying the server, which is why it is now the baseline expectation for every site rather than a feature reserved for sensitive pages.

## Encryption: keeping the traffic private

The first thing TLS provides is encryption of the traffic between the browser and the server. On plain HTTP, the contents of every request and response travel readable by anyone who can observe the network, which includes other users on shared connections, network operators, and attackers positioned in between. Encryption scrambles the traffic so that only the browser and the server can read it, and observers see only unintelligible data. This protects everything the user sends and receives, not just passwords and payments but the pages they view and the data they submit, from being read by anyone watching the connection.

## Integrity: keeping the traffic untampered

Encryption also protects integrity: an attacker who cannot read the traffic also cannot meaningfully alter it without detection. On plain HTTP, a network attacker can modify content in transit, injecting or changing what the user receives, because nothing verifies the content arrived as the server sent it. TLS prevents this tampering, so the user can trust that what they received is what the server actually sent, unaltered along the way. This matters because tampering with content in transit is a real attack, used to inject unwanted or malicious material into pages, and the integrity TLS provides shuts it down.

## Authentication: proving the server is genuine

The second main thing TLS provides is authentication of the server, through a certificate, so the browser can confirm it is really talking to the site it intended and not an impostor. Encryption alone would be insufficient if you could not be sure who you were encrypting with, because an attacker could impersonate the server. The certificate, covered on the next page, lets the browser verify the server's identity before trusting the connection. Together, encryption, integrity, and authentication mean the user is talking privately, without tampering, to the genuine server, which is the full guarantee HTTPS provides.

## Why it is now the baseline

HTTPS used to be reserved for login and payment pages, with the rest of a site on plain HTTP, but that distinction is gone: the expectation now is HTTPS for the entire site. Browsers mark plain HTTP sites as not secure, engines prefer secure sites, and modern browser features often require a secure connection to work at all. Beyond the technical pushes, there is no good reason to leave any part of a site exposed to reading and tampering when securing it is straightforward and, through widely available free certificates, free. The practical stance is that the whole site is served over HTTPS, with insecure requests redirected to it, which the following pages cover.
