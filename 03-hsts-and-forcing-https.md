# HSTS and forcing HTTPS

Having a certificate is not enough if the site still answers on plain HTTP, because users and links can still reach the insecure version, leaving a gap. The goal is to make HTTPS the only way to reach the site: redirect every insecure request to the secure version, and then use a mechanism that tells browsers to never even try the insecure version again. Together these close the window where a connection could be downgraded or intercepted.

## Redirect insecure requests

The first step is that every request to the insecure version of the site is redirected to the secure version, so a user who types the bare domain, follows an old insecure link, or otherwise arrives over plain HTTP is immediately sent to HTTPS. This redirect should be a permanent one, as the redirects reference covers, since the move to HTTPS is permanent. Without this redirect, the insecure version remains reachable, and any request that lands there first travels in the clear before any upgrade, exposing it. Redirecting all insecure requests to secure is the baseline that ensures users end up on HTTPS however they arrive.

## The gap the redirect leaves

A redirect from insecure to secure still has a small but real weakness: the very first request, before the redirect, travels over plain HTTP, and an attacker positioned on the network could intercept that initial insecure request and prevent the upgrade, keeping the user on an insecure or impostor connection. The redirect handles the normal case but does not fully close the window where an attacker could interfere with that first insecure contact. This is the gap that the next mechanism addresses, by removing the insecure attempt entirely for return visitors.

## HSTS: tell browsers to skip insecure entirely

HSTS, HTTP Strict Transport Security, is a setting the server sends that tells the browser to only ever connect to the site over HTTPS, for a specified duration, never even attempting the insecure version. Once a browser has seen this instruction, it upgrades any attempt to reach the site to secure before sending anything, so there is no insecure first request to intercept. This closes the gap the redirect leaves: rather than connecting insecurely and being redirected, the browser goes straight to secure on its own. HSTS turns HTTPS from the strongly preferred option into the only option the browser will use for the site.

## Apply HSTS carefully

Because HSTS instructs browsers to refuse the insecure version for a duration, it should be applied only once you are confident the entire site, including all subdomains if you include them, works correctly over HTTPS, because a browser that has received the instruction will not fall back to insecure even if something is broken. The duration is meaningful: a long duration is the goal for strong protection, but it also means a browser will enforce HTTPS-only for that long, so you commit to keeping HTTPS working. The standard approach is to confirm HTTPS works everywhere first, then enable HSTS, building up to a long duration once you are sure, rather than enabling a long-duration, broad policy before verifying everything is ready.

## The combination is the goal

The full picture is: a valid certificate so HTTPS works, a permanent redirect so every insecure request reaches the secure version, and HSTS so browsers stop attempting the insecure version at all. Each builds on the last. The certificate enables secure connections, the redirect ensures users reach them, and HSTS removes the insecure attempt that the redirect alone still allows. Applied together, with HSTS added once HTTPS is confirmed working site-wide, they make HTTPS not just available but enforced, which is the modern baseline. The remaining piece is ensuring the secure pages do not themselves pull in insecure resources, which is the mixed-content problem the next page covers.
