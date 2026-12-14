# AppsFlyer React Native Plugin — Feature Catalog Index

75 catalogued features across 7 categories. 6 are `removed` in 7.0.0 (F-070, F-071, F-072, F-073, F-074, F-075). They are kept as tombstone entries that point to the current API and `MIGRATION.md`. See `DIAGRAM.md` for the dependency and first-launch diagrams and the dependency table, and `TEMPLATE.md` for the entry format.

> **Verification status:** Generated and verified on **2026-12-14** against this repo (`index.ts`, `src/`, `android/`, `ios/`, `PurchaseConnector/`, `expo/`, `__tests__/`) and the pinned `@appsflyer-sdk/js-core-plugin@7.1.0` (`dist/appsflyer-sdk.js`, `dist/generated/rpc-map.js`). Native leaves past this repo's code are external artifacts (Android `af-android-plugin-bridge` 7.0.13, iOS pod `AppsFlyerRPC` 7.0.13). Their wire parsers and request structs were checked against the committed native-derived fixtures `__tests__/fixtures/android-rpc-contract.json` and `ios-rpc-contract.json`, not against native source. `last_verified` records this code audit, not end-to-end device behavior; each entry's Tests and Known Limitations sections name the coverage gaps.

> **Shared prerequisite:** every core RPC feature travels through F-002 (TurboModule RPC transport and event channel). To keep the graph readable, F-002 is not repeated in each entry's `depends_on`.

> **Business purpose:** written from code, `MIGRATION.md` and `Docs/`. Product-spec (Notion) and Jira enrichment were not run (no Notion database URL was configured). Each entry has a `> TODO:` line marking where that enrichment goes.

---

## sdkCore

Transport, SDK lifecycle (init, session-ready, start, stop), identity and low-level configuration.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-001](F-001-sdk-initialization.md) | SDK Initialization | active | both |
| [F-002](F-002-turbomodule-rpc-transport-and-event-channel.md) | TurboModule RPC Transport & Event Channel | active | both |
| [F-003](F-003-session-ready-listener.md) | Session-Ready Listener | active | both |
| [F-004](F-004-sdk-start.md) | SDK Start (session launch) | active | both |
| [F-005](F-005-new-architecture-runtime-guard.md) | New Architecture Runtime Guard | active | both |
| [F-006](F-006-plugin-identity-reporting.md) | Plugin Identity Reporting (setPluginInfo) | active | both |
| [F-007](F-007-sdk-version-retrieval.md) | SDK Version Retrieval | active | both |
| [F-008](F-008-debug-logging-toggle.md) | Debug Logging Toggle | active | both |
| [F-009](F-009-android-log-level.md) | Android Log Level | active | android |
| [F-010](F-010-sdk-kill-switch.md) | SDK Kill Switch (stop / isStopped) | active | both |
| [F-011](F-011-customer-user-id.md) | Customer User ID (CUID) | active | both |
| [F-012](F-012-appsflyer-uid-retrieval.md) | AppsFlyer UID Retrieval | active | both |
| [F-013](F-013-custom-host-configuration.md) | Custom Host Configuration | active | both |
| [F-014](F-014-min-time-between-sessions.md) | Minimum Time Between Sessions | active | both |
| [F-015](F-015-custom-install-id.md) | Custom Install ID | active | both |
| [F-016](F-016-update-vs-fresh-install-flag.md) | Update vs. Fresh-Install Flag | active | android |
| [F-017](F-017-android-app-id-override.md) | Android App ID Override | active | android |
| [F-018](F-018-android-manual-session-logging.md) | Android Manual Session Logging (logSession / onPause) | active | android |
| [F-071](F-071-removed-legacy-initsdk.md) | Removed: initSdk (combined init + start) | removed | both |

## privacyAndConsent

Consent, anonymization, identifier-collection controls, PII and partner data sharing.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-019](F-019-user-anonymization.md) | User Anonymization | active | both |
| [F-020](F-020-manual-gdpr-dma-consent.md) | Manual GDPR/DMA Consent | active | both |
| [F-021](F-021-tcf-automatic-consent-collection.md) | TCF/DMA Automatic Consent Collection | active | both |
| [F-022](F-022-advertising-identifier-collection-disable.md) | Advertising Identifier Collection Disable | active | both |
| [F-023](F-023-android-device-identifier-controls.md) | Android Device Identifier Controls | active | android |
| [F-024](F-024-android-network-data-disable.md) | Android Network Data Disable | active | android |
| [F-025](F-025-android-appset-id-optout.md) | Android App Set ID Opt-out | active | android |
| [F-026](F-026-ios-device-data-collection-controls.md) | iOS Device Data Collection Controls (IDFV, device name) | active | ios |
| [F-027](F-027-apple-ads-attribution-optout.md) | Apple Search Ads / Apple Ads Attribution Opt-out | active | ios |
| [F-028](F-028-skadnetwork-optout.md) | SKAdNetwork Opt-out | active | ios |
| [F-029](F-029-user-pii-collection-and-clearing.md) | User PII Collection and Clearing | active | both |
| [F-030](F-030-partner-postback-sharing-filter.md) | Partner Postback Sharing Filter | active | both |
| [F-031](F-031-partner-specific-data.md) | Partner-Specific Data | active | both |
| [F-072](F-072-removed-set-collect-imei.md) | Removed: setCollectIMEI | removed | android |
| [F-073](F-073-removed-att-wait-timeout.md) | Removed: ATT authorization wait timeout | removed | ios |
| [F-074](F-074-removed-set-user-emails.md) | Removed: setUserEmails (multi-email with crypt type) | removed | both |
| [F-075](F-075-removed-appsflyer-consent-class.md) | Removed: AppsFlyerConsent class | removed | both |

## eventsAndRevenue

In-app events, ad revenue and event-level custom data.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-032](F-032-in-app-event-logging.md) | In-App Event Logging | active | both |
| [F-033](F-033-ad-revenue-logging.md) | Ad Revenue Logging | active | both |
| [F-034](F-034-currency-code-setting.md) | Currency Code Setting | active | both |
| [F-035](F-035-additional-custom-data.md) | Additional Custom Data | active | both |
| [F-036](F-036-manual-location-logging.md) | Manual Location Logging | active | both |

## purchaseValidation

Server-side purchase validation and the optional Purchase Connector (legacy `NativeModules.PCAppsFlyer`).

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-037](F-037-in-app-purchase-validation-v2.md) | In-App Purchase Validation (v2) | active | both |
| [F-038](F-038-ios-receipt-validation-sandbox-toggle.md) | iOS Receipt Validation Sandbox Toggle | active | ios |
| [F-039](F-039-purchase-connector-build-time-opt-in.md) | Purchase Connector Build-Time Opt-in | active | both |
| [F-040](F-040-purchase-connector-configuration-lifecycle.md) | Purchase Connector Configuration & Observation Lifecycle | active | both |
| [F-041](F-041-storekit-version-selection.md) | StoreKit Version Selection (SK1 / SK2) | active | ios |
| [F-042](F-042-android-validation-result-listeners.md) | Android Purchase Validation Result Listeners | active | android |
| [F-043](F-043-ios-validation-info-callback.md) | iOS Purchase Revenue Validation Info Callback | active | ios |
| [F-044](F-044-google-play-purchase-data-models.md) | Google Play Purchase Data Models | active | android |
| [F-045](F-045-purchase-additional-parameters-data-sources.md) | Purchase Event Additional-Parameters Data Sources | active | both |
| [F-046](F-046-ios-consumable-transaction-logging.md) | iOS Consumable Transaction Logging (StoreKit 2) | active | ios |

## deepLinking

Conversion data, Unified Deep Linking, iOS URL entry points and push deep links.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-047](F-047-conversion-data-listener.md) | Conversion Data Listener (GCD) | active | both |
| [F-048](F-048-unified-deep-linking-listener.md) | Unified Deep Linking (UDL) Listener | active | both |
| [F-049](F-049-ios-native-deep-link-entry-points.md) | iOS Native Deep-Link Entry Points (AppsFlyerAttribution) | active | ios |
| [F-050](F-050-ios-open-url-user-activity-rpc-forwarding.md) | iOS Open-URL / User-Activity RPC Forwarding | active | ios |
| [F-051](F-051-manual-deep-link-retrigger.md) | Manual Deep-Link Re-trigger (performDeepLinking) | active | both |
| [F-052](F-052-deep-link-url-resolution-allow-list.md) | Deep-Link URL Resolution Allow-List | active | both |
| [F-053](F-053-deep-link-resolution-timeout.md) | Deep-Link Resolution Timeout | active | both |
| [F-054](F-054-deep-link-url-parameter-appending.md) | Deep-Link URL Parameter Appending | active | both |
| [F-055](F-055-push-notification-deep-link-path.md) | Push-Notification Deep-Link Path Configuration | active | both |
| [F-056](F-056-push-notification-data-handling.md) | Push-Notification Attribution Data | active | both |
| [F-057](F-057-facebook-deferred-app-links.md) | Facebook Deferred App Links | active | both |
| [F-070](F-070-removed-app-open-attribution-callbacks.md) | Removed: onAppOpenAttribution / onAttributionFailure | removed | both |

## oneLinkAndGrowth

OneLink configuration, user invites and cross-promotion.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-058](F-058-app-invite-onelink-id-configuration.md) | App-Invite OneLink ID Configuration | active | both |
| [F-059](F-059-user-invite-link-generation.md) | User-Invite Link Generation | active | both |
| [F-060](F-060-custom-branded-onelink-domains.md) | Custom / Branded OneLink Domains | active | both |
| [F-061](F-061-cross-promotion.md) | Cross-Promotion | active | both |

## platformIntegration

Uninstall measurement, Android distribution/attribution quirks, iOS build options and the Expo config plugin.

| ID | Name | Status | Platform |
|----|------|--------|----------|
| [F-062](F-062-uninstall-measurement.md) | Uninstall Measurement | active | both |
| [F-063](F-063-out-of-store-install-source.md) | Out-of-Store Install Source (Android) | active | android |
| [F-064](F-064-android-preinstall-attribution.md) | Android Pre-install Attribution | active | android |
| [F-065](F-065-android-facebook-attribution-id.md) | Android Facebook Attribution ID | active | android |
| [F-066](F-066-android-launcher-activity-referrer-collection.md) | Android Launcher-Activity Data Collection | active | android |
| [F-067](F-067-current-device-language-override.md) | Current Device Language Override (iOS) | active | ios |
| [F-068](F-068-ios-strict-mode-cocoapods-opt-in.md) | iOS Strict Mode (CocoaPods opt-in) | active | ios |
| [F-069](F-069-expo-config-plugin.md) | Expo Config Plugin | active | both |
