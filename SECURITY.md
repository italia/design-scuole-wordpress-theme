# Security Policy

Report vulnerabilities privately so maintainers can fix them before public disclosure.
Maintainers handle a confirmed report as a GitHub draft security advisory.

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 2.18.x  | :white_check_mark: |
| < 2.18  | :x:                |

Security fixes land on the latest release.
Upgrade to that release when a fix is published.

## Reporting a Vulnerability

Report security vulnerabilities privately.
Use a private channel.
Public issues, pull requests, and discussions stay closed for a suspected vulnerability.

Preferred channels, in order:

1. **GitHub Private Vulnerability Reporting** on [italia/design-scuole-wordpress-theme](https://github.com/italia/design-scuole-wordpress-theme/security/advisories/new), when the repository offers the **Report a vulnerability** button.
2. **Email** to `contatti@developers.italia.it` if private reporting is unavailable or you cannot use GitHub.

Include as much of the following as you can:

- Affected theme version (`style.css` `Version`, git tag, or commit).
- WordPress version and the role of the account used in the reproduction.
- Steps to reproduce, or a proof of concept.
- Impact on confidentiality, integrity, or availability, and who is affected.
- Optional suggested fix.

Keep the report and any proof of concept private until the maintainers publish a security advisory.

The maintainers will verify the issue and contact you on how it will be handled.

## Scope

This policy covers the Design Scuole Italia WordPress theme published from this repository, including:

- Theme PHP, JavaScript, and template code.
- File download, form, and role-related theme functions.
- Output escaping and authorization checks implemented by the theme.

Out of scope: issues that exist only in WordPress core, in a plugin, or in site configuration, with no exploit path through this theme.
A dependency CVE that affects sites using this theme may still be reported so the theme can be updated.

## Handling a report

When a report is accepted, maintainers open a draft GitHub security advisory.
Discussion and the fix stay in that draft and, when needed, in a temporary private fork.
The reporter is credited on the advisory.
GitHub may assign a CVE identifier.

When the fix is ready, maintainers publish a release and then publish the advisory.
The published advisory names the affected versions and the patched version.
Sites that use this theme should upgrade to that patched release.

## Coordinated disclosure

Please wait for the published advisory before sharing details of the vulnerability.
If a vulnerability is being exploited, maintainers cooperate with the competent CSIRT under coordinated disclosure.
