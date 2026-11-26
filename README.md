# Security Policy

Thank you for taking the time to help keep this project and its visitors safe. This document explains how to report a security issue in the **Arnob Vawal | Web Developer Portfolio** and what to expect after you do.

**Live site:** https://arnobvawal.github.io/Arnob_Vawal/

---

## Table of Contents

- [Project Overview](#project-overview)
- [Supported Versions](#supported-versions)
- [Reporting a Vulnerability](#reporting-a-vulnerability)
- [What to Include in Your Report](#what-to-include-in-your-report)
- [What to Expect](#what-to-expect)
- [Scope](#scope)
- [Out of Scope](#out-of-scope)
- [Safe Harbor](#safe-harbor)
- [Responsible Disclosure Guidelines](#responsible-disclosure-guidelines)
- [Security Practices for This Project](#security-practices-for-this-project)
- [Privacy and Personal Data](#privacy-and-personal-data)
- [Third-Party Services](#third-party-services)
- [Security Checklist for Contributors and Forks](#security-checklist-for-contributors-and-forks)
- [Recognition](#recognition)
- [Policy Updates](#policy-updates)

---

## Project Overview

This repository contains the source of my personal developer portfolio. It is a front-end focused website hosted on **GitHub Pages**. It showcases my projects, skills, notes and contact details.

Because the site is primarily static and does not run a custom server or store user accounts, the attack surface is small. Even so, I take security seriously and welcome reports about anything that could put visitors, my accounts or my deployed projects at risk.

## Supported Versions

This is a continuously deployed personal site. Only the latest version on the default branch (the one published to GitHub Pages) is supported. Older commits and forks are not maintained.

| Version | Supported |
| --- | --- |
| Latest on the default branch (live site) | Yes |
| Older commits, branches and forks | No |

## Reporting a Vulnerability

**Please do not report security issues through public GitHub issues, pull requests or social media.** Public reports can put visitors at risk before a fix is ready.

Use one of these private channels instead:

1. **GitHub private vulnerability reporting.** If it is enabled for this repository, open the **Security** tab and choose **Report a vulnerability**.
2. **Email.** Send details to **arnobvawalraj@gmail.com** with a subject line starting with `[SECURITY]`.

If you do not get a reply within the timeframe below, you can send a short follow-up, or reach out through [LinkedIn](https://www.linkedin.com/in/arnob-vawal-715701447/) without including technical details.

## What to Include in Your Report

A good report helps me understand and fix the problem faster. Where possible, please include:

- A clear description of the issue and why you think it is a security problem
- The affected page, URL, file or feature
- Steps to reproduce, including any special setup
- Proof of concept, screenshots or a short screen recording
- The potential impact (what an attacker could achieve)
- Your browser, operating system and device, if relevant
- Any suggested fix or mitigation you have in mind
- How you would like to be credited, if at all

Please do not include real personal data of other people in your report.

## What to Expect

I am a solo maintainer, so these are good-faith targets rather than guarantees:

| Stage | Target timeframe |
| --- | --- |
| Acknowledgement of your report | Within 3 days |
| Initial assessment and severity triage | Within 7 days |
| Status updates while I work on a fix | At least every 14 days |
| Fix or mitigation for confirmed issues | Depends on severity and complexity |

After a fix is released, I will let you know. If the issue is confirmed and you would like credit, I will gladly acknowledge you (see [Recognition](#recognition)).

If I determine that a report is not a security issue, I will explain why. You are welcome to reply with more information if you disagree.

## Scope

The following are in scope for reports:

- The portfolio site at `https://arnobvawal.github.io/Arnob_Vawal/`
- The source code in this repository
- Client-side issues such as cross-site scripting (XSS), unsafe handling of user input, and unsafe use of third-party scripts
- Insecure links, such as links that expose visitors to tabnabbing or redirect to malicious destinations
- Exposed secrets, tokens, keys or private data accidentally committed to the repository or its history
- Misconfigured metadata or headers that create a real, demonstrable risk
- Dependency vulnerabilities that actually affect this project
- The live demo projects linked from the portfolio, where the issue is in code I wrote:
  - Hotel Booking Confirmation Page
  - Extension List Manager
  - To-Do List

## Out of Scope

The following are generally not considered valid security reports:

- Issues in GitHub Pages, GitHub itself or other third-party platforms. Please report those to the vendor (for example through [GitHub's security program](https://bounty.github.com/)).
- Missing HTTP security headers that cannot be configured on GitHub Pages and have no demonstrable impact
- Automated scanner output with no proof of exploitability
- Social engineering, phishing or physical attacks against me or anyone else
- Denial of service, load testing or spam, including flooding the contact channels
- Clickjacking on pages with no sensitive actions
- Self-XSS that requires the victim to paste code into their own browser console
- Issues that require outdated, unsupported or heavily modified browsers
- Reports about the placeholder CV link or other unfinished content
- Best-practice suggestions with no security impact (these are still welcome as normal issues)
- Vulnerabilities in projects I did not write, or in third-party libraries not used by this site

## Safe Harbor

I support good-faith security research. If you act in accordance with this policy, I will:

- Consider your research to be authorized
- Not pursue or support legal action against you for your research
- Work with you to understand and resolve the issue quickly

To stay within this safe harbor, please:

- Make a good-faith effort to avoid privacy violations, data destruction and disruption of services
- Only interact with accounts and data you own, or have explicit permission to use
- Stop testing and report immediately if you access personal data that is not yours
- Give me reasonable time to fix the issue before sharing it publicly
- Avoid any actions that could harm other visitors or third parties

This policy does not grant permission to test systems owned by other parties, such as GitHub or other hosts, and it cannot protect you from the policies of those parties.

## Responsible Disclosure Guidelines

- Report privately first and allow a reasonable period (typically up to 90 days) for a fix before public disclosure.
- Do not exploit a vulnerability beyond what is needed to demonstrate it.
- Do not access, modify, copy or delete data that is not yours.
- Do not use a vulnerability to pivot into other systems.
- Keep details confidential until we have agreed that a fix is available or the disclosure window has passed.

## Security Practices for This Project

These are the principles I try to follow when building and maintaining the portfolio:

- **Keep it simple.** A small, mostly static site has fewer places for things to go wrong.
- **No secrets in the repository.** API keys, tokens and passwords are never committed. If something is committed by mistake, it is revoked and rotated, not just deleted.
- **Minimal third-party code.** Scripts, fonts and libraries are only added when they are needed and come from trusted sources.
- **Safe external links.** Links that open in a new tab should use `rel="noopener noreferrer"`.
- **Careful with user input.** Anything that renders user-provided content must be escaped or sanitized to prevent XSS.
- **HTTPS everywhere.** GitHub Pages serves the site over HTTPS, and links to external resources should also use HTTPS.
- **Dependency hygiene.** Dependencies are reviewed and updated regularly, and security alerts from GitHub are acted on.
- **Account protection.** My GitHub account uses strong, unique credentials and two-factor authentication.
- **Review before publishing.** Changes are checked for accidental leaks of private information before being pushed.

## Privacy and Personal Data

- The portfolio does not require visitors to create an account or log in.
- The contact section uses direct links (email, GitHub, LinkedIn, Figma and WhatsApp) and a copy-email button. Messages you send go to the platform you choose, and are subject to that platform's privacy policy.
- If analytics, a contact form or other data-collecting features are added in the future, this document and any privacy notice will be updated to describe what is collected and why.
- If you believe personal information about you has been exposed through this site, please contact me using the private channels above and I will address it promptly.

## Third-Party Services

This project relies on or links to the following services. Their security is managed by their own providers:

| Service | Purpose |
| --- | --- |
| GitHub and GitHub Pages | Source hosting and site deployment |
| LinkedIn | Professional profile link |
| Figma | Design profile link |
| WhatsApp | Direct messaging link |
| Google Search Console | Site ownership verification for search |

## Security Checklist for Contributors and Forks

If you fork this project or suggest changes, please make sure that you:

- [ ] Remove or replace all of my personal details, links and contact information
- [ ] Never commit passwords, tokens, API keys or private files
- [ ] Review any new third-party script or dependency before adding it
- [ ] Use HTTPS for all external resources
- [ ] Add `rel="noopener noreferrer"` to links that open in a new tab
- [ ] Sanitize or escape any user-supplied content before displaying it
- [ ] Remove the Google site verification tag and replace it with your own
- [ ] Enable GitHub security features on your repository, such as Dependabot alerts and secret scanning
- [ ] Turn on two-factor authentication for your GitHub account

## Recognition

I do not run a paid bug bounty program, and I cannot offer monetary rewards. I am happy to:

- Thank you publicly in the repository (with your permission)
- Provide a written acknowledgement or recommendation on request
- Credit you in the fix commit or release notes

## Policy Updates

This policy may be updated from time to time as the project grows. The latest version is always the one in the default branch of this repository.

**Last updated:** November 2026

---

Thank you for helping keep this project and its visitors safe.

*Arnob Vawal*
