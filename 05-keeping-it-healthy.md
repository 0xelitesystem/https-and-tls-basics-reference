# Keeping it healthy

HTTPS is not set up once and left alone. Certificates expire and must be renewed, configurations can fall behind as standards advance, and changes to a site can introduce mixed content or break the secure setup. Keeping HTTPS healthy means handling renewal reliably, keeping the configuration current, and checking the setup periodically rather than assuming it stays correct on its own. The failures here are common precisely because the setup feels like a one-time task when it is not.

## Renewal is the most common failure

Certificates have an expiry, and an expired certificate triggers a security warning on every visit, which is one of the most common and most visible HTTPS failures. A site that worked yesterday suddenly warns every visitor because its certificate lapsed. The defense is automatic renewal: most modern hosting and certificate setups can renew certificates automatically before they expire, removing the manual step that gets forgotten. Where renewal is automatic, the job is to confirm it is actually working, since a renewal process that silently fails leaves you exactly as exposed as no renewal. Where it is not automatic, renewal must be tracked and done before expiry, because the cost of forgetting is a site-wide warning.

## Keep the configuration current

The security layer evolves: older versions of the protocol and older cryptographic choices are found weak over time and get deprecated, while newer ones become the standard. A configuration that was strong when set up can fall behind as the older options it allows become discouraged or unsafe. Keeping the configuration current means periodically reviewing it against present standards, disabling outdated protocol versions and weak options, and enabling the current recommended ones. This is not constant work, but it is not zero either; a configuration left untouched for years may be allowing options that are no longer considered safe, which a periodic review catches.

## Test the setup against a checker

There are tools that evaluate a site's HTTPS configuration and grade it, checking the certificate, the protocol versions, the cryptographic settings, and common problems. Running such a check after setting up HTTPS, and periodically afterward, surfaces issues you would not otherwise see: a misconfiguration, a weak option still enabled, a certificate chain problem, a setting fallen behind current standards. Aiming for a strong grade on such a checker gives a concrete target and confirms the setup is sound rather than merely present. This is the HTTPS equivalent of the other pre-launch checks in this portfolio: a quick external verification that catches what assumptions miss.

## Watch for mixed content after changes

As the previous page covered, mixed content commonly appears after a move to HTTPS, but it can also creep in later whenever content or resources are added that reference insecure addresses. A change that introduces a resource by an insecure address brings mixed content to the pages using it, undermining their security and possibly breaking them as browsers block the insecure resource. Checking for mixed content is therefore not only a one-time post-migration task but something to watch after changes that add resources, especially third-party ones. Keeping pages free of mixed content over time is part of keeping HTTPS healthy, not just establishing it.

## Treat it as maintained, not done

The unifying point, shared with the rest of this portfolio's baselines, is that HTTPS is maintained rather than completed. The certificate renews on a cycle and that renewal must keep working. The configuration drifts behind standards and needs periodic review. Changes to the site can introduce mixed content. None of this is heavy ongoing work, but all of it is work that does not happen by itself, and the failures, an expired certificate, a stale weak configuration, fresh mixed content, are exactly the ones that come from treating HTTPS as a one-time setup. Building HTTPS health into the regular maintenance cadence, confirming renewal works, reviewing the configuration, re-running the checker, watching for mixed content after changes, is what keeps the secure setup actually secure over time.
