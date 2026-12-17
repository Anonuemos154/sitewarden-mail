# SiteWarden Mail

> **Alpha / Active Development.** No stable or signed binary is available yet.

SiteWarden Mail is planned as a **local-first, open-source email security and productivity client**:
one desktop application for Gmail, Microsoft 365/Outlook and standards-based mailboxes, with a
separate browser companion.

This repository is intentionally a **foundation**, not a fake “finished antivirus”. It defines the
architecture, security boundaries, provider strategy, product scope, funding model and release path
before a public beta is shipped.

## Email security, privacy and productivity

SiteWarden Mail is an open-source, local-first email security client in active alpha development. The project explores explainable phishing and sender-risk analysis, safer email viewing, privacy-preserving inbox workflows and reversible email automation for desktop users. Gmail, Microsoft 365 / Outlook and IMAP are target integrations, not production-ready providers.

### What can I evaluate today?

The alpha includes a desktop interface with synthetic demo messages, initial deterministic risk rules, a typed SafeDocument reconstruction path, basic URL normalization and a local read-only EML provider foundation in source. Evaluate the current build using the [Alpha user guide](docs/product/ALPHA_USER_GUIDE.md) and [implementation status](IMPLEMENTATION_STATUS.md). Do not connect sensitive production mailboxes.

### Frequently asked questions

**Is SiteWarden Mail a production phishing protection solution?** No. It is an open-source alpha; full provider support, hardened attachment scanning, signed installers and independent security auditing are not yet production-ready.

**Does SiteWarden Mail send mailbox contents to the cloud?** Its architecture specifies local processing and no cloud upload of raw mailbox content by default. This is a design commitment, not an independently audited guarantee.

**Who is it for?** The project targets privacy-conscious desktop email users, developers, security researchers and organizations interested in evaluating a local-first email security architecture.

**How can organizations participate?** See [commercial options](COMMERCIAL.md) and [sponsorship](SPONSORING.md) for alpha-stage evaluation and co-development opportunities.

### Kurzbeschreibung (Deutsch)

SiteWarden Mail ist ein quelloffenes E-Mail-Sicherheitsprojekt in aktiver Alpha-Entwicklung. Im Mittelpunkt stehen lokale Verarbeitung, nachvollziehbare Risikosignale, sichere E-Mail-Ansichten und reversible Postfach-Automatisierung. Gmail, Outlook / Microsoft 365 und IMAP sind geplante Integrationen; die Anwendung ist noch kein produktionsreifer Phishing-Schutz.

## Product promise

The application should combine four product classes that are usually separate:

1. **Unified email client** — multiple accounts, folders, search, compose, scheduling.
2. **Security gateway on the endpoint** — sender/authentication analysis, URL inspection,
   attachment scanning, inert Safe View, quarantine and explainable risk signals.
3. **Inbox operations** — cleanup, bulk archive/trash, unsubscribe assistance, duplicate/noise
   reduction, rules and reversible automation.
4. **Productivity layer** — snooze, reminders, recurring mail, templates, notes, follow-up
   workflows and later team features.

## Non-negotiable architecture

- Email HTML is **never rendered directly in the trusted UI**.
- OAuth passwords/tokens are **never stored in the browser extension**.
- Raw messages and attachments are processed in **separate workers** with the smallest possible
  privileges.
- No telemetry by default.
- No cloud upload of raw mailbox content by default.
- Destructive actions are reversible by default.
- Permanent delete is never a background automation.
- Security does not depend on source-code secrecy.
- Official release artifacts must be signed and reproducible as far as practical.
- The product must never advertise “100% secure”.

## Target distribution

- Windows: signed installer / Microsoft Store later.
- macOS: Developer ID signed + notarized package; Mac App Store later if useful.
- Linux: AppImage/Flatpak/deb/rpm as project maturity allows.
- Chrome Web Store: companion extension.
- Firefox AMO: companion extension.
- Microsoft Edge Add-ons: companion extension.
- GitHub Releases: source + checksums + SBOM + provenance.

## Repository map

- `docs/product/` — product scope, competitors, roadmap.
- `docs/security/` — threat model, invariants, sandbox and release security.
- `docs/business/` — monetization, funding, launch and sponsorship.
- `docs/legal/` — non-final legal/compliance notes and draft clauses.
- `docs/distribution/` — stores and official release path.
- `crates/` — planned Rust security core.
- `providers/` — Gmail, Microsoft Graph and IMAP adapters.
- `apps/desktop/` — desktop shell.
- `apps/browser-extension/` — thin browser companion only.

Read `IMPLEMENTATION_STATUS.md` before treating anything here as production-ready.

## License

SiteWarden Mail is licensed under `AGPL-3.0-or-later`. See `LICENSE` and
`LICENSE-STRATEGY.md`. SiteWarden and MSD names and logos are not granted as
trademarks by the software license.


## Commercial partnerships and sponsorship

The Community edition is open source and intended to remain free. Organizations can fund or adopt
the project through:

- **Founding sponsorships**
- **Design Partner engagements**
- **Pilot Partner engagements**
- **Enterprise / OEM / commercial licensing**
- **Professional deployment and security services**

During Alpha, paid engagements are evaluation, co-development or consulting work rather than a
production security SLA.

See [COMMERCIAL.md](COMMERCIAL.md) for commercial options and
[SPONSORING.md](SPONSORING.md) for project sponsorship.


## Download the Windows Alpha

The latest public evaluation build is published as a **GitHub prerelease**:

https://github.com/Anonuemos154/sitewarden-mail/releases/tag/alpha-latest

Choose the Windows installer asset from the release page.

> **Alpha warning:** the current desktop build is for evaluating the interface, Safe View concepts
> and security architecture. Gmail, Microsoft Graph and generic IMAP are not yet production-ready,
> and the current Windows installer may be unsigned.

### Start and test it

1. Download the Windows installer from the Alpha release.
2. Verify that the publisher/signature status matches the release notes. Alpha builds may be
   unsigned until code signing is enabled.
3. Install and launch **SiteWarden Mail**.
4. The current UI opens with synthetic demo messages so the inbox, Safe View, risk signals,
   quarantine and cleanup concepts can be explored without exposing a real mailbox.
5. Do **not** treat the current Alpha as a production security control or connect sensitive
   production mailboxes until the provider and release gates are marked ready.

See [docs/product/ALPHA_USER_GUIDE.md](docs/product/ALPHA_USER_GUIDE.md) for the exact current
capabilities and limitations.
