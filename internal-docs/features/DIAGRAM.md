# AppsFlyer React Native Plugin — Feature Diagrams

> **Verification status:** Every edge below was generated from the `depends_on` frontmatter of the active F-NNN files on **2026-12-14**, and each edge was checked against code (see Section 3 for the reason). Removed tombstones (F-070, F-071, F-072, F-073, F-074, F-075) are left out of the runtime diagrams.

## Section 1 — Declared Feature Dependencies

`A --> B` means **feature A declares B in `depends_on`**. These are implementation or workflow prerequisites, not topical similarity. Features with no declared dependencies and nothing depending on them are left out. F-002 (transport) underlies every core RPC feature and is left implicit.

```mermaid
flowchart TD
    subgraph sdkCore ["sdkCore"]
        F001["F-001<br/>SDK Initialization"]:::sdkCore
        F003["F-003<br/>Session-Ready Listener"]:::sdkCore
        F004["F-004<br/>SDK Start (session launch)"]:::sdkCore
        F006["F-006<br/>Plugin Identity Reporting (setPluginInfo)"]:::sdkCore
    end
    subgraph eventsAndRevenue ["eventsAndRevenue"]
        F032["F-032<br/>In-App Event Logging"]:::eventsAndRevenue
    end
    subgraph purchaseValidation ["purchaseValidation"]
        F037["F-037<br/>In-App Purchase Validation (v2)"]:::purchaseValidation
        F039["F-039<br/>Purchase Connector Build-Time Opt-in"]:::purchaseValidation
        F040["F-040<br/>Purchase Connector Configuration & Observation Lifecycle"]:::purchaseValidation
        F041["F-041<br/>StoreKit Version Selection (SK1 / SK2)"]:::purchaseValidation
        F042["F-042<br/>Android Purchase Validation Result Listeners"]:::purchaseValidation
        F043["F-043<br/>iOS Purchase Revenue Validation Info Callback"]:::purchaseValidation
        F044["F-044<br/>Google Play Purchase Data Models"]:::purchaseValidation
        F045["F-045<br/>Purchase Event Additional-Parameters Data Sources"]:::purchaseValidation
        F046["F-046<br/>iOS Consumable Transaction Logging (StoreKit 2)"]:::purchaseValidation
    end
    subgraph deepLinking ["deepLinking"]
        F047["F-047<br/>Conversion Data Listener (GCD)"]:::deepLinking
        F048["F-048<br/>Unified Deep Linking (UDL) Listener"]:::deepLinking
        F049["F-049<br/>iOS Native Deep-Link Entry Points (AppsFlyerAttribution)"]:::deepLinking
        F051["F-051<br/>Manual Deep-Link Re-trigger (performDeepLinking)"]:::deepLinking
        F055["F-055<br/>Push-Notification Deep-Link Path Configuration"]:::deepLinking
    end
    subgraph oneLinkAndGrowth ["oneLinkAndGrowth"]
        F058["F-058<br/>App-Invite OneLink ID Configuration"]:::oneLinkAndGrowth
        F059["F-059<br/>User-Invite Link Generation"]:::oneLinkAndGrowth
    end
    subgraph platformIntegration ["platformIntegration"]
        F066["F-066<br/>Android Launcher-Activity Data Collection"]:::platformIntegration
        F069["F-069<br/>Expo Config Plugin"]:::platformIntegration
    end

    F003 --> F001
    F004 --> F001
    F004 --> F003
    F006 --> F001
    F032 --> F001
    F037 --> F001
    F040 --> F039
    F041 --> F040
    F042 --> F040
    F043 --> F040
    F044 --> F042
    F045 --> F040
    F046 --> F040
    F047 --> F001
    F047 --> F004
    F048 --> F001
    F049 --> F001
    F051 --> F048
    F055 --> F048
    F059 --> F058
    F066 --> F001
    F069 --> F049

    classDef sdkCore fill:#4C6EF5,color:#fff
    classDef privacyAndConsent fill:#1098AD,color:#fff
    classDef eventsAndRevenue fill:#2B8A3E,color:#fff
    classDef purchaseValidation fill:#F59F00,color:#fff
    classDef deepLinking fill:#E64980,color:#fff
    classDef oneLinkAndGrowth fill:#7048E8,color:#fff
    classDef platformIntegration fill:#D9480F,color:#fff
```

---

## Section 2 — First-Launch Workflow

This diagram is chronological, not a `depends_on` graph. It follows the canonical order in `.claude/rules/bridge-patterns.md`: register all listeners synchronously, not inside `init().then()`, and call `start()` only from the session-ready callback.

```mermaid
flowchart LR
    NATIVE["iOS AppDelegate<br/>F-049 AppsFlyerAttribution<br/>buffers URL / user activity"]:::native
    IMPORT["import react-native-appsflyer<br/>F-005 New-Arch guard<br/>F-002 TurboModule"]:::sdkCore
    UDL["F-048 registerDeepLinkListener"]:::listeners
    F001["F-001 · init()<br/>+ F-006 setPluginInfo"]:::sdkCore
    FLUSH["iOS: initialize succeeded<br/>bridgeReady = true → flush"]:::native
    CONFIG["Launch configuration<br/>consent F-020/F-021, CUID F-011,<br/>privacy, host, deep-link options"]:::config
    GCD["F-047 registerConversionListener"]:::listeners
    SR["F-003 registerSessionReadyListener"]:::listeners
    READY["onSessionReady event"]:::event
    F004["F-004 · start()"]:::sdkCore
    EVENTS["Conversion data / UDL events<br/>via RNAppsFlyer_rpcEvent"]:::event

    IMPORT --> UDL --> F001 --> CONFIG --> GCD --> SR --> READY --> F004 --> EVENTS
    NATIVE -.-> F001 --> FLUSH

    classDef sdkCore fill:#4C6EF5,color:#fff
    classDef config fill:#495057,color:#fff
    classDef native fill:#D9480F,color:#fff
    classDef listeners fill:#7048E8,color:#fff
    classDef event fill:#E64980,color:#fff
```

On Android, `init` and the listener register/unregister RPCs run in FIFO order on one `listenerExecutor` thread. All other RPCs, including setters, `start` and `setPluginInfo`, run on a 4-thread `rpcExecutor` and are not ordered relative to each other or to `init`. Await a setter before `start()` when it must reach the first launch. Configuration is native runtime state: it survives background/foreground in one process, but must be applied again after a cold start. Purchase Connector setup (F-040) happens after `init()` and is independent of this sequence.

---

## Section 3 — Dependency Table

| Feature | Depends On | Verified reason |
|---------|------------|-----------------|
| F-003 | F-001 | Session-ready is emitted by the initialized native SDK |
| F-004 | F-001 | Native `start` fails before `init` (covered in `rpc-contract.test.js`) |
| F-004 | F-003 | `start()` is called from the session-ready callback (MIGRATION.md, bridge-patterns.md) |
| F-006 | F-001 | `setPluginInfo` is sent from inside `AppsFlyerSDK.init` |
| F-032 | F-001 | Only `start` and `logEvent` require init (bridge-patterns.md) |
| F-037 | F-001 | Validation is an SDK request that needs the configured dev key |
| F-040 | F-039 | The PC native module only exists in opted-in builds |
| F-041 | F-040 | `storeKitVersion` is a field of the `create()` config |
| F-042 | F-040 | Events come from listeners installed by `ConnectorWrapper` at create time |
| F-043 | F-040 | `create()` sets `PCAppsFlyer` as the PurchaseConnector delegate |
| F-044 | F-042 | The models parse the Android listener payloads |
| F-045 | F-040 | Android setters return early until `create()` has run; iOS data source is wired by `create()` |
| F-046 | F-040 | Rejects with "Connector not configured" before `create()` |
| F-047 | F-001 | Registered after `init()` in the canonical order |
| F-047 | F-004 | Conversion data comes back from the launch sent by `start()` |
| F-048 | F-001 | js-core notes UDL can only dispatch once `init()` resolves |
| F-049 | F-001 | Buffered URL/activity flushes when the `initialize` RPC succeeds |
| F-051 | F-048 | The resolution result is delivered through the UDL callback |
| F-055 | F-048 | Push deep links resolve through UDL |
| F-059 | F-058 | Invite generation needs the OneLink template ID |
| F-066 | F-001 | Native call needs the initialized SDK |
| F-069 | F-049 | The Expo plugin injects the `AppsFlyerAttribution` AppDelegate calls |

Optional relationships are left out on purpose. Examples: F-038 is an optional sandbox switch for F-037; F-056 can attribute a push without F-055; F-021 and F-020 are alternative consent paths; and F-068 is a packaging choice, not a runtime dependency.
