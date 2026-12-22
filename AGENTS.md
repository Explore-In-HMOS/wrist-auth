# Wrist Auth

Smart wearable (HarmonyOS watch) TOTP authenticator (RFC 6238). The accounts page is an `ArcList` of saved accounts, each card showing issuer, label, the current code and a ring `Progress` with the seconds left; swipe a card to delete it. The add page takes a Base32 secret in a `TextInput`, an issuer chip (Huawei, Google, Microsoft, GitHub and others) and a label chip (Personal, Work, Admin and others). Codes are computed on the watch with Crypto Architecture Kit HMAC and work offline. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder; custom `AbilityStage` (`MyAbilityStage`) |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Crypto Architecture Kit (`cryptoFramework.createSymKeyGenerator('HMAC')`, `createMac`), ArkData (`relationalStore`), ArkUI (`ArcList`, `ArcButton`), Ability Kit, Basic Services Kit |
| Permissions | None |
| Tested on | Huawei Watch 5 (README) |
| Bundle | `com.hmosdemos.wearable.wrist_auth` |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/myabilitystage/MyAbilityStage.ets` | Builds `MainRegistry` on create |
| `entry/src/main/ets/di/MainRegistry.ets` | Registers `AppDatabase` -> `AppDatabaseImpl` and `TotpScheduler` |
| `entry/src/main/ets/registry/ServiceRegistry.ts` | DI container with `@Register` and `@Resolve` decorators |
| `entry/src/main/ets/database/tables/TotpCodeTable.ets` | `TotpAccount` table: issuer, label, Base32 secret, algorithm, digits, period, created_at |
| `entry/src/main/ets/database/AppDatabaseImpl.ets`, `RDBBuilder.ets` | `wrist_auth.db` (`SecurityLevel.S1`), insert, list, delete |
| `entry/src/main/ets/totp/TotpManager.ets` | Counter to 8-byte big-endian, HMAC, dynamic truncation, zero padding |
| `entry/src/main/ets/totp/TotpScheduler.ets` | Timeout loop aligned to the next period boundary; regenerates only codes whose counter changed |
| `entry/src/main/ets/utils/Base32.ets` | RFC 4648 Base32 decode and `isValid` |
| `entry/src/main/ets/constants/Constants.ets` | Defaults: 6 digits, 30 s period, SHA1 |
| `entry/src/main/ets/model/LabelOption.ets` | `PREDEFINED_ISSUERS`, `PREDEFINED_LABELS` chips |
| `entry/src/main/ets/pages/TotpAccountsPage.ets`, `AddTotpAccountPage.ets` | List and add screens |
| `entry/src/main/ets/components/AccountDetailsCard.ets` | Code card with countdown ring |

## How codes are generated

- `counter = floor(unixSeconds / period)`; the secret is Base32-decoded, converted to an HMAC `SymKey`, and `createMac(algo)` signs the counter.
- The table supports SHA1, SHA256 and SHA512, 6 or 8 digits and any period, but `AddTotpAccountViewModel` always saves the defaults from `Constants`.
- The add page rejects secrets that fail `Base32.isValid`.
- Call `TotpScheduler.stop()` when the list page goes away; it clears the pending timeout.
- Secrets are stored as plain text in the RDB store (no `encrypt` option) and `backup_config.json` allows backup and restore. Keep that in mind before treating this as production code.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Codes depend on the device clock being correct. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Never commit real TOTP secrets, test fixtures included; use RFC 6238 test vectors.
- Get services through `@Resolve(...)`; register new ones in `MainRegistry`.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
