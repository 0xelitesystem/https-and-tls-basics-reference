# Mixed content

A page served securely over HTTPS can still undermine itself by loading some of its resources, an image, a script, a stylesheet, over insecure HTTP. This is mixed content: a secure page mixing in insecure resources. It matters because the insecure resources reopen the very exposures HTTPS was meant to close, and browsers respond by warning about the page or blocking the insecure resources outright. A page is only as secure as its least secure resource.

## What mixed content is

Mixed content occurs when a page loaded over HTTPS includes resources fetched over plain HTTP. The page itself is secure, but the insecurely loaded resources travel in the clear, subject to the same reading and tampering that HTTPS prevents for the main page. The page looks secure, with the secure indicator, but parts of it are not, which is why it is called mixed: secure and insecure content combined. This commonly happens when a resource is referenced by an insecure address, often a leftover from before the site moved to HTTPS, or a reference to a third-party resource that was specified insecurely.

## Why it undermines the page

The danger of mixed content is that the insecure resources reintroduce the exposures HTTPS closes, and depending on the resource, the consequences range from privacy loss to full compromise. An insecurely loaded image leaks what is being loaded and can be tampered with. An insecurely loaded script is far worse: a script has power over the page, so a tampered insecure script can compromise the whole secure page, defeating the point of serving it securely. This is why browsers treat mixed content seriously, especially mixed scripts: a single insecure script can undo the security of the entire page, so the secure indicator the page shows would be misleading.

## How browsers respond

Browsers respond to mixed content to protect users, and the response has grown stricter over time. They warn that a secure page contains insecure content, which undermines the trust the secure indicator was meant to convey, and for the more dangerous kinds of mixed content, like scripts, they block the insecure resources outright rather than load them. Blocking can break the page, because a resource the page needs does not load, which turns mixed content into a visible functionality problem as well as a security one. Either way, mixed content costs you: a warning that erodes trust, or blocked resources that break the page.

## How to find and fix it

The fix for mixed content is to load every resource over HTTPS, so the page is fully secure with nothing insecure mixed in. This means finding every resource the page references by an insecure address and changing it to the secure address, which usually exists since most resources are available securely. Browsers report mixed content, so the browser's own tools will show which resources on a page are loading insecurely, giving you the list to fix. The common sources are old insecure references left over from before the site used HTTPS and third-party resources specified insecurely, both of which are corrected by referencing the secure version. After moving a site to HTTPS, checking for and clearing mixed content is a necessary step.

## Check after moving to HTTPS

Mixed content is especially common right after a site moves from HTTP to HTTPS, because old references to resources by insecure addresses linger in the content, templates, and stored data. The site is now served securely, but those leftover insecure references produce mixed content on the secure pages. This is why moving to HTTPS is not complete when the certificate is in place and the redirects are set; it also requires sweeping out the insecure references so that every page loads cleanly over HTTPS with no mixed content. Verifying that pages are free of mixed-content warnings is part of confirming the site genuinely works over HTTPS everywhere, which, as the HSTS page noted, should be confirmed before enforcing HTTPS-only.
