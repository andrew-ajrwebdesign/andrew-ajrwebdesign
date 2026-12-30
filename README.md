# Andrew, AJR Web Design

I build WordPress sites that load fast and that clients can edit themselves. Each one is a custom block theme plus a small core plugin, with no page builder. I also look after SEO, speed and Google Ads for the sites I run on retainer.

[ajrwebdesign.com](https://ajrwebdesign.com) · [Case studies](https://ajrwebdesign.com/case-studies/) · [Contact](https://ajrwebdesign.com/contact/) · Freiburg, Germany

## Try my starter kit

[![The demo site: a large headline over photos of a door, a window, a staircase and shelves](https://raw.githubusercontent.com/andrew-ajrwebdesign/ajr-starter-theme/main/.github/screenshots/front.webp)](https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/andrew-ajrwebdesign/ajr-starter-theme/main/blueprint.json)

**[Open the live demo](https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/andrew-ajrwebdesign/ajr-starter-theme/main/blueprint.json)**. It starts a full WordPress in your browser with this sample site on it. You are already logged in, so choose "Edit Page" and change something.

The kit is two repositories:

- **[ajr-starter-theme](https://github.com/andrew-ajrwebdesign/ajr-starter-theme)** is how the site looks: a block theme where every section is made of core blocks and `theme.json` holds the design.
- **[ajr-starter-core](https://github.com/andrew-ajrwebdesign/ajr-starter-core)** is what must survive a theme change: business details and schema, Google tags with Consent Mode, redirects and image sizes, each one a setting in the admin.

## Client work

| Site | What I built | Score |
|---|---|---|
| [Common Shamans](https://ajrwebdesign.com/case-studies/common-shamans-wordpress-content-platform-build/) | A content library and shop, moved off Squarespace | 99 |
| [Blades Machinery](https://ajrwebdesign.com/case-studies/blades-machinery-used-machinery-website-rebuild/) | A WooCommerce catalogue of 1,170 quote-only machines, in English and Spanish | 97 |
| [OC Legal, P.A.](https://ajrwebdesign.com/case-studies/oc-legal-bilingual-law-firm-website-rebuild/) | A law firm site with every page in English and Spanish | 96 |

The score is Google PageSpeed for the live home page on mobile, out of 100: on launch day for the first two, and in November 2026 for OC Legal.

## Code worth a look

- **[Redirects.php](https://github.com/andrew-ajrwebdesign/ajr-starter-core/blob/main/src/Seo/Redirects.php)**: a redirect map you edit as plain text. A rule that points at itself, which would trap visitors in a loop, is thrown away.
- **[Tags.php](https://github.com/andrew-ajrwebdesign/ajr-starter-core/blob/main/src/Google/Tags.php)**: Google tags can wait until the visitor first scrolls or taps. Visits from an ad load them at once, so ad clicks are still counted.
- **[check-hardcoded.mjs](https://github.com/andrew-ajrwebdesign/ajr-starter-core/blob/main/bin/check-hardcoded.mjs)**: fails the build if a phone number, email address or postcode is typed into the code instead of saved as a setting.

Both repositories check the WordPress Coding Standards on every push. The plugin also runs its unit tests.
