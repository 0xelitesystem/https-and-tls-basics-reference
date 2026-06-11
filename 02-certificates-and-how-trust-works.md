# Certificates and how trust works

The authentication part of HTTPS rests on certificates. A certificate is a credential that ties a domain name to a cryptographic key, issued by an authority that browsers trust, so that a browser connecting to a site can verify it is genuinely talking to that domain and not an impostor. Understanding how this trust chain works explains why certificates have to be valid, current, and issued for the right domain, and what goes wrong when they are not.

## What a certificate proves

A certificate, presented by the server when a browser connects, asserts that the server holds the key associated with a particular domain name. The browser checks the certificate to confirm that the server it is talking to is genuinely the one authorized for the domain it intended to reach. This is what stops an attacker from impersonating a site: even if they could intercept the connection, they could not present a valid certificate for the domain, because they do not hold the authority to obtain one. The certificate is the proof of identity that makes the encrypted connection trustworthy, since encryption to an impostor would be worthless.

## The chain of trust

Browsers do not trust certificates directly; they trust a set of recognized authorities, and they trust a certificate because it was issued by one of those authorities or by an authority that one of them vouches for. This forms a chain from the site's certificate up to a trusted root that the browser already recognizes. When the chain checks out, the browser trusts the certificate; when it does not, because the issuer is not recognized or the chain is broken, the browser warns the user. This delegated trust is how browsers can verify certificates for millions of sites without knowing each one in advance: they trust the authorities, and the authorities vouch for the sites.

## Why validity and matching matter

For a browser to accept a certificate without warning, the certificate must be currently valid, not expired and not yet revoked, and it must be issued for the domain the user is actually visiting. An expired certificate triggers a warning even if everything else is fine, which is why expiry is a common cause of sudden site-wide warnings. A certificate issued for a different domain than the one being visited also fails, because the identity it proves does not match the site. These checks are what make the certificate meaningful: a valid, matching certificate from a trusted authority proves the identity, while any failure breaks the proof and warns the user.

## Free certificates are standard now

Obtaining a certificate used to cost money and effort, but free certificate authorities now make basic certificates available at no cost, and much hosting issues and manages them automatically. This is why HTTPS everywhere is now realistic for any site: the certificate, once a barrier, is free and often automatic. For most sites the practical reality is that the hosting platform obtains and renews the certificate without manual work, and the operator's job is mainly to ensure it is in place and stays valid. The cost barrier that once justified leaving sites on plain HTTP is gone.

## What a warning means to a user

When any of the trust checks fail, the browser shows a security warning, and to a user that warning is alarming and often stops them from proceeding. A failed certificate, whether from expiry, a domain mismatch, or an untrusted issuer, does not just weaken security quietly; it confronts every visitor with a warning that the site is not safe, which drives them away. This is why certificate problems are urgent: they are highly visible and they break trust immediately. Keeping the certificate valid, matching, and properly chained is not a background nicety but a requirement for the site to function without scaring off its visitors, which the page on keeping it healthy addresses.
