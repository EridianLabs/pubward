# Pubward website

Public pages for the Pubward app, served by GitHub Pages at https://pubward.com (custom domain set in the `CNAME` file; DNS on Cloudflare, records DNS only).

- Home: https://pubward.com/
- Privacy: https://pubward.com/legal/privacy.html
- Terms: https://pubward.com/legal/terms.html
- Support: https://pubward.com/support/

The old https://eridianlabs.github.io/pubward/ links redirect here with the same path, so builds that still use them keep working. Don't remove the custom domain without a plan for those links.

The same pages also stay at https://eridianlabs.github.io/Round-site/ because app build 10 links there. Keep both in step until a later build switches its links.

Fonts in `assets/fonts/` are Gabarito and Figtree (latin subset), both under the SIL Open Font License 1.1 (https://openfontlicense.org). They're served from here rather than Google Fonts so visitors' browsers don't contact Google.
