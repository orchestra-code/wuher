# wuher

## 1.1.2

### Patch Changes

- Follow RFC 9309 when several groups name the same crawler: combine their rules, let the longest matching rule win, and let Allow win a tie with Disallow. `findBlockedBots`/`analyze` no longer report a bot that a later group re-allows (e.g. a Cloudflare-managed `Disallow: /` followed by the site owner's `Allow: /`), `hasWildcardDisallow` combines `User-agent: *` groups, and `isAllowed` uses a crawler's own groups instead of mixing in the `*` rules.

## 1.1.0

### Minor Changes

- Add `extractSitemaps()` to parse `Sitemap:` directives from robots.txt content
- Add `detectCloudflareChallenge()` to identify Cloudflare bot protection in HTTP responses (managed challenge, JS challenge, Turnstile, block)
- Add Web Bot Auth interoperability: `WebBotAuthConfig` / `WebBotAuthHeaders` types, `buildKeyDirectoryUrl()`, and `validateWebBotAuthConfig()` helpers for Cloudflare verified bot integration
- Add `CloudflareDetectionResult` and `SitemapExtractionResult` types

## 1.0.1

### Patch Changes

- adding changesets and npm publish
