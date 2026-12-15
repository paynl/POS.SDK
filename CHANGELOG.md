<img src="https://www.pay.nl/uploads/1/brands/main_logo.png" width="100px"/>

# PayNL POS.SDK changelog

## Android softpos

#### v0.0.133 - 15-12-2026
- fix: prevent app crash when closing dialog in background

#### v0.0.132 - 28-09-2026
- feat: add activationStatus check retry
  - Default value: 3s, 5s, 10s, 20s -> Then throw error
  - Values can be configured via `configurationBuilder.setTerminalActivationTimeouts`
- fix: license param null error

#### v0.0.131 - 07-09-2026
> [!WARNING]
> Dropped support for CPOC core. Please migrate to MULTI, and GCP-P as fallback

- chore: drop support for CPOC core
- feat: update networking rules in SDK
  - Added DNS resolvers including DHCP
  - Added timeouts for DNS, connect, request, response
  - Added retry flows:
    - If failed to resolve DNS/connect/upload request -> Full retry
    - If connection dropped while waiting on response -> Use transaction:Get to get status

#### v0.0.129 - 21-08-2026
- fix: update initSDK to check if terminal is still activated

#### v0.0.128 - 21-07-2026
- chore: added timestamp to transaction
- chore: limit logsfile to 5MB

#### v0.0.127 - 09-07-2026
- feat: add AUTH-only to transaction types

#### v0.0.126 - 09-07-2026
- feat: add Idempotency key to route transactions and activations to the correct PayNL core

#### v0.0.125 - 07-07-2026
- feat: add bottomMargin & bottomMarginColor for pinpad layout. Allowing you to push up the pinprompt on screen

#### v0.0.124 - 02-07-2026
- fix: returns needsLogin is API could not find terminal details

#### v0.0.123 - 16-06-2026
- chore: more debug logging

#### v0.0.122 - 02-06-2026
- fix: Add missing data for MAT

#### v0.0.121 - 29-05-2026
- fix: kernel error -6 for MC cards

#### v0.0.120 - 29-05-2026
- feat: query for SDK logging (max 2 days)
- fix: loginViaCredentials flow
- fix: pinpad incorrect PIN message

#### v0.0.117 - 27-05-2026
- feat: add more pinpad styling options
- fix: pinpad touch hitbox

#### v0.0.116 - 18-05-2026
- fix: add transactionGuid property for SendTicketViaEmail
- fix: prevent nullpointer exception

#### v0.0.115 - 01-05-2026
- fix: Route sendTicket to correct Core
- feat: testConnection to core
- fix: cancel payment race-condition
- fix: disable connection pooling
- chore: Add new PayNL Core: GCP-P

#### v0.0.108 - 31-03-2026
- fix: crash with empty terminal info

#### v0.0.107 - 31-03-2026
- feat: update configuration to allow disabling/enable Pinpad scrambling
- chore: disable pinpad scrambling by default

#### v0.0.106 - 25-03-2026
- fix: sendlogs

#### v0.0.105 - 24-03-2026
- feat: Add maskedPan to transaction result

#### v0.0.104 - 24-03-2026
- feat: Add customerKey & binData to transaction result
- fix: proguard rules

#### v0.0.103 - 23-03-2026
- fix: expiresAt is now correct in getActivationCode

#### v0.0.102 - 19-03-2026
- chore: improved logs

#### v0.0.101 - 26-02-2026
- chore: add 16KB page size support

#### v0.0.100 - 25-02-2026
- chore: add DNS resolver (uses Google or Cloudflare resolvers)

#### v0.0.99 - 16-02-2026
- chore: add request timing logs

#### v0.0.98 - 29-01-2026
- fix: Improved activation flow

#### v0.0.97 - 29-11-2025
- fix: Transaction processing timeout increased from 10s to 30s

#### v0.0.96 - 29-11-2025
- BREAKING: Transaction processing timeout decreased from 60s to 10s

#### v0.0.95 - 29-11-2025
- chore: improved logging

#### v0.0.94 - 13-11-2025
- chore: MULTI core is default now

#### v0.0.92 - 08-09-2025
- chore: improve logging

#### v0.0.91 - 08-09-2025
- fix: prevent MainThreadException during sendLogs

#### v0.0.88 - 19-08-2025
- fix: hotfix for refunds

#### v0.0.87 - 18-08-2025
- feat: cancelPayment checks whether it is possible to cancel the payment. It will throw an error if it cannot

#### v0.0.83 - 12-08-2025
- fix: retry init kernel when failure detected

#### v0.0.82 - 12-08-2025
- fix: prevent app crash when scanning MIFARE before starting payment

#### v0.0.81 - 11-08-2025
- fix: dual screen pinprompt fix

#### v0.0.80 - 11-08-2025
- fix: better error handling for sounds

#### v0.0.78 - 07-08-2025
- fix: better handling for NFC reader

#### v0.0.76 - 07-08-2025
- feat: add support for printing tickets using Sunmi printers

#### v0.0.75 - 06-08-2025
- fix: prevent app crash when scanning mifare before/after payment

#### v0.0.72 - 06-08-2025
- feat: added support for Mifare

#### v0.0.70 - 04-08-2025
- feat: allow context to be updated

#### v0.0.66 - 29-07-2025
- fix: rework builder patterns to fix proguard issue

#### v0.0.63 - 28-07-2025
- fix: correctly handle pin prompt cancel

## Android Sunmi hardpos

#### v0.0.58 - 15-12-2026
- fix: prevent app crash when closing dialog in background

#### v0.0.57 - 28-09-2026
- feat: add activationStatus check retry
  - Default value: 3s, 5s, 10s, 20s -> Then throw error
  - Values can be configured via `configurationBuilder.setTerminalActivationTimeouts`

#### v0.0.56 - 07-09-2026
> [!WARNING]
> Dropped support for CPOC core. Please migrate to MULTI, and GCP-P as fallback

- chore: drop support for CPOC core
- fix: Bancontact CHIP flow
- feat: update networking rules in SDK
  - Added DNS resolvers including DHCP
  - Added timeouts for DNS, connect, request, response
  - Added retry flows:
    - If failed to resolve DNS/connect/upload request -> Full retry
    - If connection dropped while waiting on response -> Use transaction:Get to get status

#### v0.0.54 - 21-08-2026
- fix: update initSDK to check if terminal is still activated

#### v0.0.53 - 12-08-2026
- fix: battery drain issues

#### v0.0.52 - 21-07-2026
- chore: added timestamp to transaction
- chore: limit logsfile to 5MB

#### v0.0.51 - 09-07-2026
- feat: add AUTH-only to transaction types

#### v0.0.50 - 09-07-2026
- feat: add Idempotency key to route transactions and activations to the correct PayNL core

#### v0.0.49 - 02-07-2026
- fix: lower minSdk from 26 to 25

#### v0.0.48 - 02-07-2026
- fix: returns needsLogin is API could not find terminal details

#### v0.0.47 - 17-06-2026
- fix: Pin skip error

#### v0.0.46 - 16-06-2026
- chore: more debug logging

#### v0.0.45 - 02-06-2026
- fix: Add missing data for MAT

#### v0.0.44 - 29-05-2026
- feat: query for SDK logging (max 2 days)
- fix: loginViaCredentials flow

#### v0.0.42 - 18-05-2026
- feat: add MULTI_CARD exception (SV-0013)
- fix: add transactionGuid property for SendTicketViaEmail
- fix: prevent nullpointer exception

#### v0.0.41 - 01-05-2026
- fix: Route sendTicket to correct Core
- feat: testConnection to core
- fix: disable connection pooling

#### v0.0.40 - 29-04-2026
- chore: Add new PayNL Core: GCP-P

#### v0.0.38 - 31-03-2026
- fix: crash with empty terminal info

#### v0.0.37 - 24-03-2026
- feat: Add maskedPan to transaction result

#### v0.0.36 - 24-03-2026
- feat: Add customerKey & binData to transaction result
- fix: proguard rules

#### v0.0.35 - 23-03-2026
- fix: expiresAt is now correct in getActivationCode

#### v0.0.34 - 19-03-2026
- chore: improved logs
- fix: cleanup RKI connection after keyloading

#### v0.0.33 - 27-02-2026
- fix: show when offline PIN is incorrect

#### v0.0.32 - 25-02-2026
- chore: add DNS resolver (uses Google or Cloudflare resolvers)

#### v0.0.31 - 16-02-2026
- chore: add request timing logs

#### v0.0.30 - 29-01-2026
- fix: Improved activation flow

#### v0.0.29 - 29-11-2025
- fix: Transaction processing timeout increased from 10s to 30s

#### v0.0.28 - 19-01-2026
- fix: disable reader buzzer

#### v0.0.27 - 19-01-2026
- fix: relaunch trx could not be cancelled

#### v0.0.26 - 29-11-2025
- BREAKING: Transaction processing timeout decreased from 60s to 10s

#### v0.0.25 - 13-11-2025
- chore: MULTI core is default now

#### v0.0.23 - 08-09-2025
- fix: prevent MainThreadException during sendLogs

#### v0.0.20 - 18-08-2025
- chore: improve battery consumption
- feat: cancelPayment checks whether it is possible to cancel the payment. It will throw an error if it cannot

#### v0.0.18 - 11-08-2025
- fix: better error handling for sounds

#### v0.0.17 - 07-08-2025
- feat: add support for printing tickets

#### v0.0.15 - 06-08-2025
- feat: added support for Mifare

#### v0.0.11 - 04-08-2025
- feat: allow context to be updated

#### v0.0.8 - 29-07-2025
- fix: rework builder patterns to fix proguard issue

## Android PAX hardpos

#### v0.0.46 - 15-12-2026
- fix: prevent app crash when closing dialog in background

#### v0.0.45 - 28-09-2026
- feat: add activationStatus check retry
  - Default value: 3s, 5s, 10s, 20s -> Then throw error
  - Values can be configured via `configurationBuilder.setTerminalActivationTimeouts`
- fix: improve kernel error messages

#### v0.0.44 - 07-09-2026
> [!WARNING]
> Dropped support for CPOC core. Please migrate to MULTI, and GCP-P as fallback

- chore: drop support for CPOC core
- fix: Bancontact CHIP flow
- feat: update networking rules in SDK
  - Added DNS resolvers including DHCP
  - Added timeouts for DNS, connect, request, response
  - Added retry flows:
    - If failed to resolve DNS/connect/upload request -> Full retry
    - If connection dropped while waiting on response -> Use transaction:Get to get status

#### v0.0.42 - 21-08-2026
- fix: NFC type
- fix: update initSDK to check if terminal is still activated

#### v0.0.41 - 21-07-2026
- chore: added timestamp to transaction
- chore: limit logsfile to 5MB

#### v0.0.40 - 09-07-2026
- feat: add AUTH-only to transaction types

#### v0.0.39 - 09-07-2026
- feat: add Idempotency key to route transactions and activations to the correct PayNL core

#### v0.0.38 - 02-07-2026
- fix: returns needsLogin is API could not find terminal details

#### v0.0.37 - 16-06-2026
- chore: more debug logging

#### v0.0.36 - 02-06-2026
- fix: Add missing data for MAT

#### v0.0.35 - 29-05-2026
- feat: query for SDK logging (max 2 days)
- fix: loginViaCredentials flow

#### v0.0.33 - 18-05-2026
- fix: add transactionGuid property for SendTicketViaEmail
- fix: prevent nullpointer exception

#### v0.0.32 - 01-05-2026
- fix: Route sendTicket to correct Core
- feat: testConnection to core
- fix: disable connection pooling

#### v0.0.31 - 29-04-2026
- chore: Add new PayNL Core: GCP-P

#### v0.0.29 - 31-03-2026
- fix: crash with empty terminal info

#### v0.0.28 - 24-03-2026
- feat: Add maskedPan to transaction result

#### v0.0.27 - 24-03-2026
- feat: Add customerKey & binData to transaction result
- fix: proguard rules

#### v0.0.26 - 23-03-2026
- fix: expiresAt is now correct in getActivationCode

#### v0.0.25 - 19-03-2026
- chore: improved logs

#### 0.0.24 - 27-02-2026
- chore: update kernel
- fix: offline pin prompt
- fix: show when offline PIN is incorrect
- fix: auto retry on failed contactless scan

#### v0.0.23 - 27-02-2026
- fix: Improve beeps during PIN prompt

#### v0.0.22 - 25-02-2026
- chore: add DNS resolver (uses Google or Cloudflare resolvers)

#### v0.0.21 - 16-02-2026
- chore: add request timing logs

#### v0.0.20 - 29-01-2026
- fix: Improved activation flow

#### v0.0.19 - 29-11-2025
- fix: Transaction processing timeout increased from 10s to 30s

#### v0.0.17 - 19-01-2026
- fix: Add missing PIN_WAITING event
- fix: PIN cancel did not dismiss the overlay

#### v0.0.15 - 29-11-2025
- BREAKING: Transaction processing timeout decreased from 60s to 10s

#### v0.0.13 - 13-11-2025
- chore: MULTI core is default now

#### v0.0.12 - 08-09-2025
- fix: prevent MainThreadException during sendLogs

#### v0.0.10 - 18-08-2025
- feat: cancelPayment checks whether it is possible to cancel the payment. It will throw an error if it cannot

#### v0.0.8 - 11-08-2025

- fix: better error handling for sounds

#### v0.0.7 - 07-08-2025

- feat: add support for printing tickets

#### v0.0.5 - 06-08-2025

- feat: added support for Mifare

#### v0.0.4 - 04-08-2025

- feat: allow context to be updated

#### v0.0.2 - 29-07-2025

- fix: rework builder patterns to fix proguard issue

## iOS - Tap to Pay on iPhone

#### v0.0.49 - 07-09-2026
> [!WARNING]
> Dropped support for CPOC core. Please migrate to MULTI, and GCP-P as fallback

- chore: drop support for CPOC core

#### v0.0.48 - 31-08-2026
- chore: Add Idempotency key to HTTP requests

#### v0.0.47 - 28-05-2026
- feat: query for SDK logging (max 2 days)
- chore: add HTTP logging
- fix: loginViaCredentials flow

#### v0.0.39 - 01-05-2026
- fix: Route sendTicket to correct Core
- feat: testConnection to core

#### v0.0.38 - 29-04-2026
- chore: Add new PayNL Core: GCP-P

#### v0.0.37 - 03-04-2026
- fix: correctly map cancel action to CANCELLED status

#### v0.0.36 - 26-03-2026
- fix: small fixes for loginViaCode

#### v0.0.35 - 24-03-2026
- feat: Add maskedPan to transaction result

### v0.0.34 - 24-03-2026
- feat: Add customerKey & binData to transaction result

### v0.0.32 - 09-01-2026
- fix: show correct tradename during service injection

### v0.0.28 - 22-10-2025
- feat: add refund

### v0.0.24 - 20-08-2025
- fix: improve error reporting during startPayment

## React Native

#### v0.0.106 - 28-09-2026
- feat: add activationStatus check retry
  - Default value: 3s, 5s, 10s, 20s -> Then throw error
  - Values can be configured via `configurationBuilder.setTerminalActivationTimeouts`
- fix: add missing `object` property to info request
- chore: bump version Android Softpos SDK

#### v0.0.105 - 07-09-2026
- chore: bump version Android Softpos SDK

#### v0.0.103 - 07-09-2026
- chore: bump version iOS Softpos SDK
- chore: bump version Android Softpos SDK

#### v0.0.102 - 31-08-2026
- chore: bump version iOS Softpos SDK

#### v0.0.101 - 25-08-2026
- chore: bump version Softpos SDK
- feat: add support for networking configuration
  - for Android softpos, use v0.0.130 or higher
  - for Sunmi Hardpos, use v0.0.55 or higher
  - for PAX Hardpos, use v0.0.43 or higher
  - for iOS, not supported

#### v0.0.100 - 21-08-2026
- chore: bump version Softpos SDK

#### v0.0.97 - 21-07-2026
- chore: bump version Softpos SDK

#### v0.0.96 - 09-07-2026
- chore: bump version Softpos SDK

#### v0.0.95 - 07-07-2026
- chore: bump version Softpos SDK

#### v0.0.94 - 02-07-2026
- chore: bump version Softpos SDK

#### v0.0.92 - 02-06-2026
- chore: bump version Softpos SDK

#### v0.0.91 - 29-05-2026
- feat: query for SDK logging (max 2 days)
- chore: bump version Softpos SDK
- chore: bump version iOS SDK

#### v0.0.90 - 26-05-2026
- chore: bump version Softpos SDK

#### v0.0.87 - 18-05-2026
- chore: bump version Softpos SDK

#### v0.0.84 - 01-05-2026
- chore: Add new PayNL Core: GCP-P
- chore: bump version iOS SDK
- chore: bump version Softpos SDK

#### v0.0.81 - 03-04-2026
- chore: bump version iOS SDK

#### v0.0.80 - 31-03-2026
- chore: bump version Softpos SDK

#### v0.0.77 - 24-03-2026
- chore: bump version Softpos SDK

#### v0.0.76 - 24-03-2026
- chore: bump version Softpos SDK

#### v0.0.73 - 25-02-2026
- chore: bump version Softpos SDK
- feat: Add customerKey & binData to transaction result

#### v0.0.71 - 25-02-2026
- chore: bump version Softpos SDK

#### v0.0.68 - 22-10-2025
- fix: updated getOfflineQueue to async function to prevent blocking JS thread

#### v0.0.57 - 22-10-2025
- feat: add missing refund

#### v0.0.55 - 03-10-2025
- feat: add missing setConfiguration function

#### v0.0.54 - 08-09-2025
- chore: update dependency to 0.0.91

#### v0.0.51 - 18-08-2025
- feat: cancelPayment checks whether it is possible to cancel the payment. It will throw an error if it cannot

#### v0.0.49 - 12-08-2025
- chore: update PAY.POS dependencies

#### v0.0.48 - 07-08-2025
- feat: add support for printing tickets

#### v0.0.45 - 04-08-2025
- feat: added support for Mifare

#### v0.0.42 - 04-08-2025
- fix: hotfix to prevent app crash after app back in foreground

#### v0.0.41 - 29-07-2025
- fix: rework builder patterns to fix proguard issue

#### v0.0.38 - 28-07-2025
- fix: correctly cast response models from offline processing
