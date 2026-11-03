# kyulabs fork

Upstream godot-x/revenuecat **2.3.0** (RevenueCat iOS 5.81.1 / Android purchases 10.14.1) + a purchase-recovery
addition. Release assets are overlays: install upstream 2.3.0 as usual, then copy the overlay over it
(`ios/plugins/revenue_cat/GodotxRevenueCat.{debug,release}.xcframework`, `android/revenue_cat/revenue_cat.{debug,release}.aar`).

## Why
Upstream reports only a count (`{"active_entitlements": n}`) in `customer_info` / `customer_info_changed` /
`restore_finished`. A purchase whose `purchase_result` never reaches the game — app killed mid-purchase, iOS Ask to Buy /
SCA, Android pending payment approved later — is finished by RevenueCat on the next launch, but the game never learns of
it, so a consumable is charged and never granted.

## What it adds (additive — existing keys unchanged)
| where | added |
|---|---|
| `customer_info` · `customer_info_changed` · `restore_finished` | `transactions`: `[{transaction_id, revenuecat_id, product_id, purchase_date, is_sandbox}]` — every non-subscription purchase |
| Android | `customer_info_changed` is actually emitted (`UpdatedCustomerInfoListener`); upstream 2.3.0 declares it but never sends it |

`transaction_id` is the store id — the same value `purchase_result` sends (iOS `storeTransactionIdentifier` = StoreKit
id, Android `storeTransactionId` = Google order id). `revenuecat_id` is RevenueCat's own id. On Android the array may
arrive as a JavaObject list.

The game pays every listed transaction it has not recorded (and should guard against paying purchases made before it
started recording).

## Build
Same as upstream (`make setup-godot` + headers, then `build-apple` / `build-android`). Only Godot's generated headers are
needed for the iOS plugin. Android needs `local.properties` with `sdk.dir` and JDK 17.
