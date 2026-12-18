# Security policy

## Reporting a vulnerability

Please report security problems in Svidas privately, not in a public issue:
use **Report a vulnerability** on the Security tab of
[patapim-code/svidas-release](https://github.com/patapim-code/svidas-release/security).

Include what you found, the version, and the steps to reproduce it. Test only against your
own copy of Svidas and sites you own or have permission to test.

What to expect:

- a reply within 7 days;
- a fix, or a signed virtual patch that running copies pick up within the hour, as soon as we
  have confirmed the problem;
- credit in the release notes, if you want it.

## Supported versions

Only the latest release gets fixes. Svidas updates its rules through the signed patch feed,
so keep that feed switched on.

## Checking a download

Every release carries `SHA256SUMS` and a signed build record from GitHub:

```sh
sha256sum -c SHA256SUMS --ignore-missing
gh attestation verify <file> --repo patapim-code/svidas-release
```

A file that fails either check was not built by our release workflow: do not run it.
