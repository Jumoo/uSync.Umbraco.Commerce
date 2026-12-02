# Security policy

## Supported versions

uSync.Umbraco.Commerce ships one release line per Umbraco major and follows the
[Jumoo support lifecycle](https://docs.jumoo.co.uk/SupportLifecycles). A version gets all
fixes until its end of standard support, security fixes only from then until its end of
life, and nothing after that.

| Version | Branch | Standard support ends | Security fixes end |
| --- | --- | --- | --- |
| 19.x | `v19/main` | June 2027 | December 2027 |
| 18.x | `v18/main` | December 2026 | June 2027 |
| 17.x | `v17/main` | November 2027 | November 2028 |
| Older | — | Ended | Ended |

Security fixes are free for every version inside its support period, and never need an
active licence.

## Reporting a vulnerability

Please report security problems privately, not in a public issue.

Email **security@jumoo.co.uk** with:

- the package and version affected
- what the problem is and what an attacker could do with it
- steps to reproduce it, or a proof of concept

<!-- package-specific:start -->
This package reads and writes uSync config files (XML) under the site's `uSync/Commerce` folder,
and its serializers resolve store/currency/tax/payment data straight from those files during
import. If the issue involves file paths, XML parsing, or values from a synced file being trusted
without validation, say so — those get sequenced first.
<!-- package-specific:end -->

## What happens next

1. We acknowledge your report within a few working days.
2. We confirm the problem, work on a fix, and keep you updated.
3. We agree a disclosure date with you, release the fix for every supported version it
   affects, and publish a GitHub security advisory. We credit you unless you would rather
   we didn't.
