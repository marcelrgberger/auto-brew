# AutoBrew: product facts for legal generation

Internal project documentation. Migrated on 2026-12-15 from [the shared legal repository](https://github.com/digitalfreedom-co-za/legal/tree/59e17cf). Tracking: [migration and verification ticket](https://github.com/marcelrgberger/auto-brew/issues/63).

The records below retain their original dates. They were not reverified against live services, store settings or current code during this documentation move. Reconcile them before the next legal generation; unresolved items remain in the tracking ticket. Later verified project records take precedence over this historical snapshot. Shared templates and canonical company details remain in `digitalfreedom-co-za/legal`. Signed contracts and AVV PDFs belong in Paperless Business, not Git.

References to numbered profile sections in the preserved text refer to the [original product profile](https://github.com/digitalfreedom-co-za/legal/blob/59e17cf/internal/PRODUCT_PROFILE.en.md), not to a current portfolio-wide assumption.

### AutoBrew (Homebrew updater and GUI, macOS menu-bar app)

macOS 14+ `za.co.digitalfreedom.AutoBrew` (menu-bar app with widget extension and command-line helper).
No backend. Recorded 2026-10-15 from the app repo `auto-brew` (version 2.5.2: `Sources/`, `project.yml`,
`Info.plist`, `LICENSE`, `README.md`).

| § 2 row | Exception for AutoBrew | Consequence |
|---|---|---|
| — (§ 1 sales channel) | **Not sold, not distributed through a store.** Direct distribution only: Developer-ID-signed and notarized DMG/ZIP on GitHub Releases (`marcelrgberger/auto-brew`) and the Homebrew cask `autobrew` in the tap `marcelrgberger/homebrew-tap`; updates through Sparkle (EdDSA-signed appcast on GitHub, `SUFeedURL` = `raw.githubusercontent.com/marcelrgberger/auto-brew/main/appcast.xml`). Not on the App Store or Google Play. Free of charge and open source under the **MIT License** (copyright holder DigitalFreedom Global LLC). No in-app purchase, no subscription, no paid feature, no StoreKit or RevenueCat. The only money flow is a voluntary **GitHub Sponsors** link (`github.com/sponsors/marcelrgberger`) opened in the browser; it unlocks nothing. | The seller matrix of § 1 has no row for this app: there is no seller and no purchase, and neither Apple nor Google stands between the Provider and the user. The Provider is the distributor and licensor directly. `SUBSCRIPTION_TERMS` and `REFUND_POLICY` are not shipped; the store minimum terms in `EULA` §§ 19 and 20 have no addressee. Withdrawal instruction, Button-Lösung and cancellation button stay off — not because a store sells, but because nothing is sold. The software licence is the MIT License; the generated EULA is adapted to it (§§ 3, 4, 5, 14, 22 per its `generated-for` header). GitHub, Inc. (US) is a recipient for downloads, update checks and Sponsors. See the open item below. |
| AI features sending user content to a third party | **None.** No AI feature, no AI SDK. | No AI consent dialog; `AI_TRANSPARENCY_NOTICE` is not shipped. |
| Analytics SDK · Crash reporting SDK · Install attribution | **None.** No analytics, crash reporting, AdServices token or advertising identifier (checked against `Sources/` and the single SPM dependency, Sparkle 2.x). | No consent dialog, no analytics or crash recipient. |
| Server-side hosting | **No user data hosted by the Provider.** AutoBrew has no backend. The app contacts directly from the Mac: `formulae.brew.sh` (cask catalog and 365-day install statistics); the user's own Homebrew installation through `brew` (Homebrew servers, GitHub and the package download servers; Homebrew's own analytics stay as the user configured them — AutoBrew does not set `HOMEBREW_NO_ANALYTICS`); on request the official Homebrew install script from `raw.githubusercontent.com`; the iTunes Search API (`itunes.apple.com/search`, app name as search term) and `icon.horse` (homepage host name) for icons; `api.github.com` for release notes of casks hosted on GitHub; HTTP `HEAD` requests to cask download URLs for the file size; the Sparkle appcast on GitHub. Local data only: app user-data snapshots (default `~/Library/Application Support/AutoBrew/Snapshots/`, or a user-chosen folder such as an external drive, held as a security-scoped bookmark), the cool-off ledger `UpdateLedger.json`, upgrade history and pending updates in Application Support, preferences in `za.co.digitalfreedom.AutoBrew.plist`. **Automatic pre-upgrade snapshots are on by default** ("Snapshot apps before auto-upgrade"; skipped below 10 GiB free space by default); automatic cleanup of old snapshots is off by default, retention 90 days when enabled. | The privacy policy lists each endpoint with its recipient and states that nothing reaches the Provider. Reading another app's user data for a snapshot is a device access recorded in the § 8b table as strictly necessary for the function the user set up; no consent switch. |
| Health data | **None.** | `HEALTH_DISCLAIMER` and `CONSUMER_HEALTH_DATA_POLICY` are not shipped. |

Rows of § 2 that hold unchanged: no advertising, no user accounts, no user-generated content visible
to others, local notifications only (`UNUserNotificationCenter`, with an in-app toggle).

**Languages.** The app ships `en`, `de`, `fr`, `it`, `nl`, `pl`, `pt-BR` and `es`. Without a store
there is no storefront language list to derive the matrix from (`LOCALIZATION_POLICY` § 2); the legal
texts are generated in exactly these eight languages, `en` and `de` included.

**Legal hub.** Shipped: Privacy Policy, Terms of Use, EULA, Imprint, Trademark, Open-Source Licenses.
Being added: `SUPPORT_AND_UPDATE_POLICY`, `COORDINATED_VULNERABILITY_DISCLOSURE`,
`CRA_USER_INFORMATION` and the California Notice at Collection as a standalone page (Privacy Policy
§ 17.4 extract). The adaptations per document are recorded in the `generated-for` header of each
generated file in the app repo.

**Open items (AutoBrew).**

- **Template branch for direct distribution** — the templates have no branch for a free, directly
  distributed open-source app. The seller logic (§ 1 here, `TERMS_OF_SERVICE` § 14, `EULA` §§ 2, 17.5,
  19–21, `SUBSCRIPTION_TERMS`, `REFUND_POLICY`, `LEGAL_FRAMEWORK_OVERVIEW`) assumes the App Store or
  Google Play; `OPEN_SOURCE_NOTICES` § 1.1 also assumes store distribution, and the `EULA` restrictions
  (§ 5) assume the app itself is not open source. The AutoBrew wording
  exists only in the app's generated texts until a conditional block (no store, no seller, no price,
  MIT licence, voluntary donations) is added here upstream.
- **CRA scope** — whether a free MIT-licensed app with voluntary donations, published by a company
  that sells other apps, is made available in the course of a commercial activity under the Cyber
  Resilience Act has not been assessed. The legal hub ships `CRA_USER_INFORMATION` and the § 4 support
  period regardless.
