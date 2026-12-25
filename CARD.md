# Strata — Digital Wallet & Card Management App

> **Customizable Flutter Accelerator · Creative Realm Designs**

A polished Flutter digital wallet and fintech accelerator for iOS and Android featuring multi-card management, spring-physics card carousels, peer-to-peer transfers, currency conversion with live fee breakdowns, searchable transaction activity, spending analytics, PIN security, and light/dark theme parity.

---

## Snapshot

| Attribute | Details |
| :--- | :--- |
| **Niche / Category** | Fintech & Digital Wallet (Multi-Card Banking UI) |
| **Platforms** | iOS & Android (adapts to tablets with a navigation rail) |
| **Dart SDK** | `^3.5.0` (Flutter 3.38+ recommended, from `pubspec.yaml` & `README.md`) |
| **State Management** | `flutter_riverpod` (`^2.5.1`) with async repository interfaces |
| **Navigation** | `go_router` (`^14.2.7`) |
| **Local Persistence** | `shared_preferences` (`^2.3.2`), `path_provider` (`^2.1.4`) |
| **Utilities & Media** | `intl` (`^0.19.0`), `image_picker` (`^1.2.3`), `image` (`^4.12.0`), `cupertino_icons` (`^1.0.8`) |
| **Typography** | Bundled variable font: Bricolage Grotesque (SIL OFL 1.1) |
| **Testing** | `flutter_test`, `integration_test`, 34 test files (436 passing tests per upstream docs) |
| **Codebase Size** | 130 Dart files across `lib/` (11 screen modules) |
| **License** | MIT — see [`LICENSE`](./LICENSE) |

---

## Architecture & Key Screens

Built around strict separation of configuration (`lib/config/`), data models (`lib/models/`), async repository contracts (`lib/services/`), domain-scoped Riverpod providers (`lib/providers/`), and screen modules (`lib/screens/`):

- **`splash/`** — Animated layered mark and wordmark reveal honoring system Reduce Motion
- **`auth/`** — Three-slide onboarding, sign in / sign up (Apple & Google sign-in button layouts ready for live SDK wiring), password reset, 6-digit OTP verification, and 4-digit custom PIN keypad
- **`home/`** — Consolidated balance across cards, quick actions (`Add`, `Send`, `Convert`, `More`), weekly spending breakdown derived directly from transactions, and recent activity feed
- **`cards/`** — Toggle between stacked wallet view and spring-physics card carousel, card details, freeze/unfreeze controls, and card limits
- **`add_card/`** — Live card preview form with color picker; persists only masked last-four metadata, never full card numbers or CVVs
- **`send/`** — Recipient lookup by handle/email/name, amount entry, review step, and confirmation result
- **`convert/`** — Multi-currency conversion calculator with custom keypad, indicative rate, and visible fee breakdown
- **`transactions/`** — Day-grouped searchable activity ledger, filter sheet (card, category, date range), and transaction detail/edit views
- **`profile/` & `more/`** — Account settings, avatar picker, in-app notifications sheet, statements, limits, and support
- **`shell/`** — Responsive bottom navigation bar / tablet navigation rail

---

## Showcase Assets

19 verified clean visual assets (excluding 7 upstream screenshots that display a third-party demo email address) live in [`showcase_assets/`](./showcase_assets/):

| Flow | Files |
| :--- | :--- |
| **First Run & Auth** | `splash.gif`, `onboarding-1.png`, `onboarding-2.png`, `onboarding-3.png`, `sign-up.png`, `create-pin.png`, `strata-icon.png` |
| **Core Wallet (Light)** | `home.png`, `wallet.png`, `cards-carousel.png`, `add-card.png` |
| **Moving Money & Activity** | `send.png`, `convert.png`, `activity.png`, `activity-filter.png` |
| **Sheets & Dark Mode** | `notifications.png`, `demo-settings.png`, `home-dark.png`, `cards-carousel-dark.png` |

---

## White-Label Customization Scope — Creative Realm Designs

This accelerator is structured for rapid single-file theming and clean backend swaps:

1. **Instant Brand Re-Skin** — Update product name, tagline, light/dark color tokens, radii, motion springs, and timing in `lib/config/`; swap the vector mark and regenerate launcher icons via `tool/make_icons.py`.
2. **Seed & Content Replacement** — Replace bundled JSON fixtures in `assets/data/` with client-specific cards, currencies, merchants, and help copy.
3. **Production Backend & Auth** — Implement the async interfaces in `lib/services/` (`AuthRepository`, card, transaction, and FX repositories) against the client's banking/BaaS provider, plus real `sign_in_with_apple` and `google_sign_in` SDKs.
4. **Compliance & Security Hardening** — Wire biometric unlock, encrypted key storage, KYC/AML onboarding steps, certificate pinning, and production telemetry.
5. **QA & App Store Launch** — Execute automated widget/integration test suites across target iOS/Android devices and prepare store builds.

> **Branding Note:** Customizable Flutter Accelerator · Creative Realm Designs  
> **License Attribution:** Built on open-source MIT-licensed Flutter code; full license text preserved in [`LICENSE`](./LICENSE).
