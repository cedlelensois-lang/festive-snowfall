# Security Policy · Politique de sécurité

## Supported versions · Versions maintenues

| Version | Supported |
|---|---|
| 2.x | ✅ |
| 1.x | ❌ |

## Reporting a vulnerability

Please **do not open a public issue**. Use GitHub's private reporting instead: *Security → Report a vulnerability* on this repository. We aim to reply within 7 days.

## Signaler une vulnérabilité

Merci de **ne pas ouvrir de ticket public**. Utilisez le signalement privé de GitHub : *Security → Report a vulnerability* sur ce dépôt. Nous visons une réponse sous 7 jours.

## Security design · Conception

- Settings are saved through the WordPress Settings API (nonce + `manage_options` capability checks handled by core).
- Every setting is validated against a whitelist or bounded range (dates via `checkdate`, colours via `sanitize_hex_color`, integers clamped, banner/flake types whitelisted, CSS selector sanitized and length-limited).
- All admin output is escaped (`esc_html`, `esc_attr`, `esc_url`).
- Front-end configuration is passed as JSON with `JSON_HEX_TAG | JSON_HEX_AMP | JSON_HEX_APOS | JSON_HEX_QUOT`, so it cannot break out of the `<script>` element.
- The JavaScript never uses `innerHTML`; the CSS selector is only passed to `querySelector` inside `try/catch`.
- No AJAX/REST endpoints, no custom database queries, no file writes.
- The only outgoing request is a read-only call to the public GitHub API for updates (no site data sent, results cached 12 h). Update packages are only accepted when their URL exactly matches this repository's asset for the release being installed; WordPress core downloads and installs them.

## Supply chain · Chaîne de distribution

Sites install new releases automatically, so the GitHub account and the release pipeline are part of the attack surface.

- GitHub Actions are pinned to commit SHAs and kept up to date by Dependabot; the release job is the only one with write access and stores no credentials.
- Each release ships `festive-snowfall.zip.sha256`.
- Recommended repository settings for maintainers: two-factor authentication on the owner account, **immutable releases** enabled, a tag ruleset protecting `v*` (no update / no deletion), and branch protection on `main`.

Les sites installent automatiquement les nouvelles versions : le compte GitHub et la chaîne de publication font donc partie de la surface d'attaque. Réglages recommandés : double authentification sur le compte, **releases immuables** activées, règle de protection des tags `v*` (ni modification ni suppression) et protection de la branche `main`.
