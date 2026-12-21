# Security policy

Please do not disclose a suspected vulnerability in a public issue, pull
request, or discussion.

1. If the repository's
   [Security tab](https://github.com/potatohoney-p/weasley-deepmind/security)
   offers **Report a vulnerability** (GitHub private vulnerability reporting),
   use it.
2. If that option is unavailable, open an issue in
   [`potatohoney-p/weasley-deepmind`](https://github.com/potatohoney-p/weasley-deepmind/issues)
   titled "Security contact request" that asks for a private contact. Do not
   include any details of the vulnerability in the issue. The maintainer will
   reply there with a private channel.

In the private report, include the affected version or commit, reproduction
steps, impact, and suggested mitigations. Remove API keys, memory contents,
personal data, and live database credentials from the report.

The maintainer will acknowledge a complete report, investigate it, and publish
a coordinated fix and advisory when appropriate.

## Supported versions

Security fixes are made on the default branch (`main`). No GitHub release has
been published. The only npm version, `weasley-deepmind@1.0.0`, was built from
an older commit and does not include fixes made since then; see the README for
running the repository locally.
