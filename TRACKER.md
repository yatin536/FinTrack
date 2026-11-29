# FinTrack Fix Tracker

Baseline commit: `36b4681` (v2.3). Line numbers are valid for that commit only.
Source prefix for all short paths: `app/src/main/java/com/example/fintrack/`.

## 0. How to use this file

1. Read sections 0 and 1 before touching code.
2. Take the first unchecked task in the lowest-numbered phase. Do not skip phases unless the user says so.
3. Locate the code by function name. Use the line number only as a hint.
4. Re-read the code and confirm the defect still exists before changing anything.
5. Write a failing test first. Then fix. Then run the test.
6. One task per commit. Put the task ID in the commit message, e.g. `fix(P0-4): confirm status on review approve`.
7. When done, change `[ ]` to `[x]` and add a row to section 10 (Session log).
8. If a task is wrong or obsolete, change `[ ]` to `[!]` and add a one-line reason. Do not delete it.
9. If you find a new defect, add a task under the right phase with the next free ID.
10. Never log, commit or paste real SMS bodies, account numbers or balances. Redact digits in samples.
11. Tasks marked `(UI-review)` were found by a second reviewer and not re-verified. Verify before fixing.

Status marks: `[ ]` open, `[x]` done, `[!]` rejected or obsolete, `[~]` in progress.

## 1. Environment notes

- Cloud sessions have no Android SDK. `./gradlew test` will not run there. Use section 9B to test parser code.
- Do not run `./gradlew` release tasks: `keystore.properties` is absent and release signing will fail.
- The app has zero `Log` calls. Add logging (task P1-1) before debugging anything on a device.
- Onboarding always creates a user with a random UUID. `user_default` is never the active user on a real install. Test every fix with a non-default `userId`.

## 2. Phase P0 — Make captured data visible and correct

- [ ] **P0-1** Pass `userId` to the transaction query in `getDashboardSummary`.
  - File: `data/local/AppDatabaseHelper.kt:2206`
  - Change `getTransactionsWithDetails(limit = 500)` to pass `userId = userId`.
  - Done when: Home shows Spent, Received, chart and recent list for a UUID user.

- [ ] **P0-2** Pass `userId` to the transaction queries in `FinancialIntelligenceEngine`.
  - File: `engine/FinancialIntelligenceEngine.kt:59` and `:220`
  - Change `getTransactionsWithDetails(limit = 1000)` to pass `userId = userId`. Remove the `.filter { it.userId == userId }` that follows.
  - Done when: Insights lists spending for a UUID user.

- [ ] **P0-3** Fix account lookup in `updateCurrentBalance`.
  - File: `data/local/AppDatabaseHelper.kt:941` (lookup at `:943`), `getAccountById` at `:1093`
  - Add a lookup by account ID that does not filter on user, and use it here.
  - Done when: SMS balance reconciliation and manual "Set balance" change the balance for a UUID user.

- [ ] **P0-4** Set `status = CONFIRMED` when a reviewed transaction is approved.
  - File: `data/local/AppDatabaseHelper.kt`
  - Add `put(COL_TXN_STATUS, TransactionStatus.CONFIRMED.name)` in: `updateTransactionAccount` (`:1621`), `resolveImportedSmsAlert` transaction update (`:1248`), `resolveVerificationEvent` CONFIRMED branch (`:2720`).
  - Done when: an approved bank transaction leaves the review queue and changes the account balance.

- [ ] **P0-5** Remove every `userId: String = User.DEFAULT_USER_ID` default in `AppDatabaseHelper` and the engines.
  - Make `userId` a required parameter so the compiler lists every caller. Fix each caller.
  - Known wrong callers:
    - `AppDatabaseHelper.kt:810` `getAccounts()` inside `deleteAccount`
    - `AppDatabaseHelper.kt:1237` `getImportedSmsAlerts()` inside `resolveImportedSmsAlert` (also limited to the newest 200 rows; query by ID instead)
    - `TransactionRepository.kt:323` `findMatchingMessageRule(sender, fullBody)`
    - `TransactionRepository.kt:753` `getAccountById(resolvedAccountId)`
    - `engine/CreditCardPaymentEngine.kt` `getAccounts()` default argument and `findMatchingRecentManualPayment(creditCard.id, parsed.amount)`
    - `engine/TransferMatchingEngine.kt` `getAccounts()` and `getTransactionsWithDetails(limit = 30)`
    - `engine/AccountIdentificationEngine.kt:61` `getAccountAliases()`
  - Done when: project compiles with no default user arguments left in the data and engine layers.

- [ ] **P0-6** Write `user_id` in inserts that omit it.
  - File: `data/local/AppDatabaseHelper.kt`
  - Add the user column in: `recordReconciliation` (`:1119`), `addAccountAlias` (`:1282`), `recordCreditCardPayment` (`:1496`), `recordBankTransfer` (`:1553`). Add `userId` to `ReconciliationLog` and `AccountAlias` writes.
  - Scope `findTransactionByFingerprint` (`:1354`) and `findTransactionByRefNumber` (`:1372`) by user.
  - Done when: a manual transfer and a reconciliation log created by a UUID user are visible to that user.

- [ ] **P0-7** Split `updateAccount` so metadata edits never rewrite the balance.
  - File: `data/local/AppDatabaseHelper.kt:960`
  - Create `updateAccountMetadata(account)` that does not write `initial_balance`. Keep balance changes only in `updateCurrentBalance`.
  - Add the missing columns to the metadata write: `bill_status`, `last_confirmed_bal`, `last_confirmed_at`.
  - Switch these callers to the metadata function: `TransactionRepository.kt:424`, `:489`, `:571`, `:585`, `:763`; `AppDatabaseHelper.kt:1892`.
  - Keep `AppDatabaseHelper.kt:1771` as a balance change.
  - At `TransactionRepository.kt:580` reload the account before copying it; the current copy overwrites the available credit saved at `:571`.
  - Done when: a card purchase SMS with no "Avl Lmt" increases the card outstanding, and bill status changes persist.

- [ ] **P0-8** Stop double-counting in `confirmBillPaid`.
  - File: `data/local/AppDatabaseHelper.kt:2378` (rows written at `:2417` and `:2441`), `getNetTransactions` at `:834`
  - Write one `CARD_PAYMENT` row with `source = bank`, `destination = card`. Delete the second insert.
  - Do not store available credit in `last_confirmed_bal` (`:2410`).
  - Done when: paying 1,000 from a bank lowers the bank by 1,000 and the card outstanding by 1,000.

- [ ] **P0-9** Replace the learned ignore-rule snippet.
  - File: `data/local/AppDatabaseHelper.kt:1984` `extractSafeFilterSnippet`, used in `rejectTransaction` (`:1802`)
  - Build the rule from sender plus the full body with digits removed. Match the whole normalised body, not a three-word prefix.
  - Show the rule text to the user before saving it.
  - Done when: rejecting one ICICI debit with "learn rule" does not ignore the next ICICI debit.

- [ ] **P0-10** Tighten alias matching.
  - File: `engine/AccountIdentificationEngine.kt:79-93`
  - Require sender match AND a whole-word match of the alias digits. Today it is sender OR substring.
  - File: `data/local/AppDatabaseHelper.kt:1258` — take the last-4 from the parser, not from the first 4 digits in the body.
  - Done when: after one debit-card SMS, a credit-card SMS from the same sender is not sent to the bank account.

- [ ] **P0-11** Reload the account before reconciling.
  - File: `engine/BalanceReconciliationEngine.kt` `reconcile`; callers `TransactionRepository.kt:512`, `:564`, `:574`, `:756`
  - Read the account again after the transaction insert, then compare.
  - Done when: an SMS whose balance matches the ledger writes no reconciliation log.

## 3. Phase P1 — Make SMS capture observable

- [ ] **P1-1** Add logging to the SMS path.
  - Files: `receiver/SmsBroadcastReceiver.kt:36`, `:42`; each step of `processIncomingSms` in `data/repository/TransactionRepository.kt:318`
  - Log sender header, step name, outcome and exception class. Never log the body.
  - Done when: `adb logcat -s FinTrackSms` shows one line per received SMS.

- [ ] **P1-2** Handle the permission result.
  - File: `MainActivity.kt:48-52`, `:105-117`
  - Store the result. On denial show a persistent banner with "Grant" and "Open settings" actions.
  - Add a help line for Android 15+: App info → menu → "Allow restricted settings".
  - Done when: denying the permission leaves a visible, actionable banner.

- [ ] **P1-3** Add an SMS Health screen and link it from Profile.
  - Reuse `ui/alerts/SmsIntelligenceScreen.kt` (currently has no caller).
  - Show: permission state, time of last captured SMS, counts by status (processed, review, ignored, duplicate).
  - Done when: the screen opens from Profile and shows live counts.

- [ ] **P1-4** Wire the Verification screen. `(UI-review)`
  - Files: `ui/MainAppShell.kt:347` (banner tap is a no-op), `:379` ("Open Verification Center" goes Home); `ui/verification/VerificationScreen.kt` has no caller.
  - Done when: a pending card-payment verification can be opened and resolved.

- [ ] **P1-5** Add a "Paste SMS to test" tool.
  - Take sender and body. Run the parser and account matcher without saving. Show every parsed field.
  - Done when: a pasted SMS shows its parse result or the reason it was rejected.

- [ ] **P1-6** Make the empty state depend on permission. `(UI-review)`
  - File: `ui/dashboard/DashboardScreen.kt:340`
  - Done when: without permission the text says so and offers the grant action.

- [ ] **P1-7** Add a battery help entry.
  - List steps for Samsung, Xiaomi, Realme, Vivo and Oppo: set battery to Unrestricted and enable Autostart.
  - Done when: the entry is reachable from the SMS Health screen.

## 4. Phase P2 — Inbox import

- [ ] **P2-1** Pass the SMS timestamp through the pipeline.
  - Files: `receiver/SmsBroadcastReceiver.kt:27`, `data/repository/TransactionRepository.kt:318`, `parser/ParsedTransaction.kt` (`timestamp` defaults to now)
  - Read `messages[0].timestampMillis`. Add a `timestamp` parameter to `processIncomingSms` and `IndianBankSmsParser.parse`.
  - Done when: a transaction's time equals the SMS time.

- [ ] **P2-2** Add a dedupe key to `imported_sms`.
  - File: `data/local/AppDatabaseHelper.kt` (bump `DATABASE_VERSION` to 8, add migration)
  - Add column `source_key` = SHA-256 of sender + timestamp + body. Add a unique index on `(user_id, source_key)`.
  - Skip processing when the key already exists.
  - Done when: importing the same inbox twice creates no new rows.

- [ ] **P2-3** Create `SmsInboxImporter`.
  - Query `Telephony.Sms.Inbox.CONTENT_URI` for `_id`, `address`, `body`, `date`, filtered by a start date.
  - Process oldest first. Wrap each batch in one DB transaction. Emit one data-changed signal at the end.
  - Report progress as processed and total counts.
  - Done when: a 90-day import completes and transactions appear with their original dates.

- [ ] **P2-4** Do not reconcile balances from old messages during import.
  - Apply only the newest balance per account once the import finishes.
  - Done when: an import leaves each balance equal to the newest SMS balance.

- [ ] **P2-5** Add import UI.
  - First run after permission grant: offer 30, 90 or 180 days.
  - Settings: add "Rescan messages" with a date range.
  - Done when: both entry points start the importer and show progress.

- [ ] **P2-6** Catch up on app start.
  - On each app start import everything newer than the last captured SMS time.
  - Done when: messages received while the app was killed appear after the next open.

## 5. Phase P3 — Parser

All tasks are in `parser/IndianBankSmsParser.kt` unless stated.

- [ ] **P3-1** Add the corpus in section 9A as a JVM unit test.
  - File: `app/src/test/java/com/example/fintrack/SmsCorpusTest.kt` (new)
  - Assert amount, direction, bank, last-4 and merchant for each row. Assert `null` for the reject rows.
  - Done when: the test exists and fails on the rows marked FAIL in 9A.

- [ ] **P3-2** Ask the user for 20+ real messages with digits redacted. Add them to the corpus.

- [ ] **P3-3** Add a sender allowlist.
  - Accept alphanumeric operator headers such as `VM-HDFCBK` and `JD-HDFCBK-S`. Reject senders that are phone numbers.
  - Save rejected bank-like messages to a "could not read" list instead of creating transactions.
  - Done when: corpus row N9 (personal message) returns `null`.

- [ ] **P3-4** Identify the bank from the sender first.
  - Function: `identifyBank` (`:499`)
  - Add a header-to-bank map. Use the body only when the sender is unknown.
  - Strip UPI handles (`@okhdfcbank`, `@okicici`, `@oksbi`, `@okaxis`, `@ybl`, `@paytm`) before body matching.
  - Use word boundaries. Remove bare substring checks for `AU`, `YES`, `BOB`, `SBI`, `PNB`, `KMB`, `UNION`, `INDUS`.
  - Apply the same rule to `isBankSender` (`:544`, `CAN`, `YES`) and `isMerchantSender` (`:533`, `OLA`, `CRED`).
  - Done when: rows T14, T23, T24 return the correct bank.

- [ ] **P3-5** Extend debit and credit verbs.
  - `DEBIT_PATTERNS` (`:63`): add `sent`, `debit`, `dr\.?`, `transaction ... done`.
  - `CREDIT_PATTERNS` (`:67`): add `cr\.?`.
  - Done when: rows T1, T8, T16, T19, T26 parse.

- [ ] **P3-6** Fix amount extraction.
  - `AMOUNT_PATTERN` (`:75`), `extractAmount` (`:337`)
  - Accept `Rs:500.00`. Accept a bare number after `debited by`, `credited by`, `debited for`.
  - Pick the amount next to the transaction verb. Skip amounts that follow `bal`, `balance`, `limit`.
  - Done when: rows T6, T21, T26 return the right amount.

- [ ] **P3-7** Reject non-transactions.
  - Return `null` when the body contains `failed`, `declined`, `unsuccessful`, `requested`, `will be debited`, `is due`.
  - Return `null` for offers: `flat`, `upto`, `get ... cashback`, `use code`.
  - Done when: rows N2, N3 return `null`.

- [ ] **P3-8** Fix merchant extraction.
  - `MERCHANT_PATTERNS` (`:123`), `extractMerchant` (`:409`)
  - Add patterns: `At <X> On`, `; <X> credited`, `UPI/P2M/<ref>/<X>`, `trf to <X>`, `towards <X>`, `Info: <X>`, `from VPA <X>`.
  - Stop at `Not you`, `Call`, `SMS BLOCK`, `If not`.
  - Reject candidates that are all digits, a currency amount, or a pronoun.
  - Done when: no corpus row returns a phone number, `You`, `Block`, `Clearing`, `Inr 500` or `Rs 500` as merchant.

- [ ] **P3-9** Fix reference extraction.
  - `REF_PATTERN` (`:117`)
  - Add `UPI:<digits>`, `UPI <12 digits>`, `Ref <digits>`, `RRN:<digits>`, `Refno <digits>`. Require at least 6 characters.
  - File: `data/repository/TransactionRepository.kt:365` — skip the duplicate-by-reference check for references under 6 characters.
  - Done when: rows T1, T3, T10, T12, T13, T18, T23 return the reference.

- [ ] **P3-10** Fix instrument and credit-limit detection.
  - `CREDIT_CARD_PATTERNS` (`:29`): treat `Bank Card` and `Card no.` as a card unless `debit card` is present.
  - `AVAILABLE_CREDIT_PATTERN` (`:87`): add `avl limit` and `avl lmt`.
  - Done when: rows T2, T11 are `CREDIT_CARD` and T11, T15 return available credit.

- [ ] **P3-11** Fix last-4 extraction and matching.
  - `ACCOUNT_LAST4_PATTERN` (`:111`): match masked digits after a bank name without `a/c` (row T4).
  - File: `engine/AccountIdentificationEngine.kt:97` — match with `endsWith` so a 3-digit mask (ICICI `XX123`) matches a 4-digit account.
  - Done when: row T4 returns `1234` and a 3-digit mask resolves to the right account.

- [ ] **P3-12** Fix the categoriser.
  - Files: `parser/ExpenseCategorizer.kt`, `data/model/Category.kt`
  - Match keywords on word boundaries. Check the merchant first, then the body.
  - Remove or lengthen short keywords: `vi`, `act`, `auto`, `gas`, `power`, `coin`, `sip`, `nse`, `bse`, `store`, `hotel`, `ola`, `jio`, `food`, `water`, `shell`, `metro`, `toll`.
  - Done when: rows T24, N3 are not categorised as Bills & Utilities.

- [ ] **P3-13** Fix the fingerprint.
  - File: `engine/SmsFingerprintEngine.kt`
  - Use the SMS timestamp (after P2-1) and a hash of the normalised body.
  - Done when: a re-delivered SMS is dropped and two real same-amount payments one minute apart are both kept.

- [ ] **P3-14** Tighten correlation.
  - File: `engine/TransactionCorrelationEngine.kt`
  - Condition B: match last-4 as a whole word in the existing body. Condition D: remove the `bankName == "Bank"` shortcut.
  - Done when: two unrelated same-amount debits within 5 minutes stay separate.

- [ ] **P3-15** Do not create an expense from a merchant order SMS alone.
  - Files: `parser/IndianBankSmsParser.kt:137`, `data/repository/TransactionRepository.kt:393`
  - Hold merchant order messages as correlation hints. Create the transaction only from the bank message.
  - Done when: an "order placed" SMS with no bank SMS creates no transaction.

- [ ] **P3-16** Correct the README claim about a sender fast-path filter (`README.md:99`) once P3-3 is done.

## 6. Phase P4 — Security

- [ ] **S-1** Close the lock-screen bypass. `(UI-review)`
  - Files: `ui/auth/AuthScreen.kt:418` ("+ New Vault"), `:115-128`; `ui/profile/ProfileSettingsScreen.kt:930-935`
  - Require an existing profile's PIN before creating another profile. Require the target profile's PIN on switch.
  - Delete the global PIN overwrite at `AuthScreen.kt:125` and the fallback in `data/local/PinManager.kt:154-158`.
  - Done when: no profile can be opened without its own PIN.

- [ ] **S-2** Fix "Change PIN". `(UI-review)`
  - File: `ui/profile/ProfileSettingsScreen.kt:1042-1087`
  - Verify and set the PIN for the active `userId`. Enforce exactly 6 digits.
  - Done when: the old PIN stops working after a change.

- [ ] **S-3** Add auto-lock and screenshot protection. `(UI-review)`
  - Files: `MainActivity.kt`, `ui/MainAppShell.kt:91`, `data/local/SessionManager.kt:60`
  - Lock when the app is in the background for more than 60 seconds. Call `isSessionValid()` on resume.
  - Set `WindowManager.LayoutParams.FLAG_SECURE` in `MainActivity.onCreate`.
  - Done when: returning after 60 seconds shows the lock screen and screenshots are blocked.

- [ ] **S-4** Bind biometric unlock to a key. `(UI-review)`
  - File: `ui/auth/AuthScreen.kt:178-207`
  - Use `BiometricPrompt.CryptoObject` with a Keystore key that requires user authentication. Require `BIOMETRIC_STRONG`. Store the biometric flag per user.
  - Done when: unlock fails if the cipher is not authorised.

- [ ] **S-5** Stop storing non-financial messages.
  - Files: `data/repository/TransactionRepository.kt:341-350`, `data/local/AppDatabaseHelper.kt:1182` (`body` written in plaintext at `:1188`)
  - For ignored messages store only sender header, timestamp and reason. Do not store the body.
  - Encrypt the body for stored rows. Purge rows older than 90 days.
  - Make the consent text true: `MainActivity.kt:161`, `ui/profile/ProfileSettingsScreen.kt:797`, `:1113`, `:1116`.
  - Done when: an OTP SMS leaves no body text in the database.

- [ ] **S-6** Remove the hardcoded fallback key.
  - File: `data/local/SecurityManager.kt:27-30`, `:57-59`
  - Throw on Keystore failure. Cache the `SecretKey` after the first load.
  - Catch decrypt failures per row in the list loaders so one bad row cannot crash the screen.
  - Keep a test-only key provider for JVM tests.
  - Done when: no key material exists in source and a corrupt row is skipped with a log line.

- [ ] **S-7** Harden PIN lockout.
  - File: `data/local/PinManager.kt:142-147`, `:196-203`
  - Escalate: 30 s, 1 min, 5 min, 15 min, 1 h. Keep the failure count across lockouts.
  - Reset a lockout deadline that is further ahead than the longest lockout (reboot case).
  - Compare hashes with `MessageDigest.isEqual`. Run PBKDF2 off the main thread (`ui/auth/AuthScreen.kt:124`, `:329`).
  - Done when: lockout grows with repeated failures and is correct after a reboot.

- [ ] **S-8** Remove the hardcoded identity.
  - Files: `data/model/User.kt:36`, `data/local/SessionManager.kt:46-50`, `:75`, `:97`, `data/local/AppDatabaseHelper.kt:663-672`, `:716-728`, `:2852-2863`
  - Use a neutral name. Stop renaming users called "User". Stop writing inside `getUsers`.
  - Do not seed a default user or default account on fresh installs.
  - Done when: `grep -rn "Yatin" app/src` returns nothing.

- [ ] **S-9** Clean the repository and build config.
  - Remove `FinTrack-v1.0.apk` and both PDFs from git.
  - Change `applicationId` and `namespace` from `com.example.fintrack` in `app/build.gradle.kts`.
  - Add `app/proguard-rules.pro` (referenced, missing). Set `isMinifyEnabled = true` for release.
  - Skip the release signing config when `keystore.properties` is absent.
  - Remove the unused `kotlin.serialization` plugin.
  - Done when: `./gradlew assembleDebug` passes and no binaries are tracked.

- [ ] **S-10** Add confirmation dialogs for delete and reverse. `(UI-review)`
  - Files: `ui/transactions/TransactionsScreen.kt:352`, `:380`; `ui/MainAppShell.kt:272`

- [ ] **S-11** Prepare the Play Console SMS permission declaration (non-code). Use case: SMS-based money management.

## 7. Phase P5 — UI and state

All tasks in this phase are `(UI-review)`. Verify each before fixing.

- [ ] **U-1** Remember flows and key them on the active user.
  - Files: `ui/MainAppShell.kt:107-118`, `ui/profile/ProfileSettingsScreen.kt:96`, `:111`
  - Wrap each flow in `remember(activeUserId)`. Remove `userRefreshTrigger` (written, never read).
  - Done when: switching profile refreshes Home and Activity at once.

- [ ] **U-2** Move screen state into ViewModels. Use `rememberSaveable` for form fields.
  - Done when: rotation keeps the unlocked state and form input.

- [ ] **U-3** Add `BackHandler` to sub-screens. Delete unused template code: `ui/main/*`, `Navigation.kt`, `NavigationKeys.kt`, `data/DataRepository.kt`, Navigation3 dependencies.

- [ ] **U-4** Use the app theme in glass components. File: `ui/components/GlassComponents.kt:60`, `:164`, `:283` (replace `isSystemInDarkTheme()`).

- [ ] **U-5** Fix the review sheet. File: `ui/components/TransactionReviewSheet.kt:199`, `:213`, `:221`.
  - Word the question by kind and direction. Show the full SMS. Add a UI path for `confirmCreditCardPayment`.

- [ ] **U-6** Wire or remove the currency selector. Files: `theme/Theme.kt:15`, `ui/profile/ProfileSettingsScreen.kt:630`.

- [ ] **U-7** Fix wrong values.
  - Debits show `+₹`: `ui/dashboard/DashboardScreen.kt:841`, `data/model/Money.kt` `formatSigned`.
  - "Today's Spends" shows the last 20 of any date: `ui/dashboard/DashboardScreen.kt:312`.
  - "Largest expenses" returns month spend: reorder branches in `engine/FinancialIntelligenceEngine.kt:261` and `:287`.
  - Manual adjust shows "Verified via SMS": `ui/accounts/AccountsScreen.kt:381`.

- [ ] **U-8** Validate money input.
  - Files: `ui/accounts/AccountsScreen.kt:783-784`, `ui/components/CommonDialogs.kt:64`, `:104`, `:280`, `ui/components/BillPaidDialog.kt:260`
  - Parse with `Money.fromString`. Reject NaN, Infinity and negatives. Accept Indian digit grouping.

- [ ] **U-9** Fix dead controls.
  - `ui/MainAppShell.kt:271` (card Edit is a no-op)
  - `ui/dashboard/DashboardScreen.kt:574`, `:650` ("Mark Bill Paid" opens details)
  - `ui/components/CommonDialogs.kt:143-146` (note not shown, category not reset, blank account accepted, no date)
  - `ui/accounts/AccountsScreen.kt:746`, `:780` (blank-name error hidden)

- [ ] **U-10** Move database reads off the main thread. Files: `ui/auth/AuthScreen.kt:87`, `ui/profile/ProfileSettingsScreen.kt:123`.

- [ ] **U-11** Page the transaction list and add list keys. Files: `ui/MainAppShell.kt:113`, `ui/dashboard/DashboardScreen.kt:348`, `ui/components/CommonDialogs.kt:327`, `ui/transactions/TransactionsScreen.kt:206`.

- [ ] **U-12** Accessibility.
  - Raise touch targets to 48dp: `ui/accounts/AccountsScreen.kt:332`, `:479`, `ui/dashboard/DashboardScreen.kt:966`.
  - Raise 10–11sp text to 12sp or more. Add content descriptions and roles. Add scroll and `imePadding` to onboarding.

- [ ] **U-13** Remove fabricated defaults. Files: `ui/components/UserDetailsSheet.kt:131`, `ui/accounts/CreditCardDetailsScreen.kt:146`, `ui/accounts/AccountsScreen.kt:434`, `ui/components/BillPaidDialog.kt:62`.

- [ ] **U-14** Fix dashboard analytics. File: `data/local/AppDatabaseHelper.kt`.
  - `generateTrendPoints` (`:2277`): exclude bill notices and refunds from expense.
  - `:2206`: remove the 500-row cap for period totals; filter by date in SQL.
  - Align Monthly and Yearly buckets with the selected period.
  - `:2254`: parse the due date and fill `daysRemaining`.
  - `engine/FinancialIntelligenceEngine.kt:143-151`, `:269`: exclude transfers, card payments and bill notices from spend.

## 8. Phase P6 — Architecture, then features

- [ ] **A-1** Migrate to Room with SQLCipher. Store amounts as INTEGER paise. Drop per-field encryption. Write a migration from schema v7.
- [ ] **A-2** Remove full-table loads: `getAccountById` (`AppDatabaseHelper.kt:1093`), `getUserById` (`:2931`), balance per account (`:1108`).
- [ ] **A-3** Wrap `processIncomingSms` in one DB transaction. Emit one change signal per run, not one per write.
- [ ] **A-4** Split `AppDatabaseHelper` into DAOs. Add dependency injection.
- [ ] **A-5** Replace `Double` with `Money` in models, repository and UI.
- [ ] **A-6** Add database and multi-user tests (Robolectric). Add a GitHub Actions workflow that builds and runs unit tests.
- [ ] **A-7** Decide `deleteAccount` behaviour: it deletes the other account's transfer rows (`AppDatabaseHelper.kt:801`).
- [ ] **A-8** Update `androidx.biometric` (alpha) and `androidx.fragment` (1.6.2) in `gradle/libs.versions.toml`.

Feature backlog (start only after P0–P3):

- [ ] **F-1** Budgets per category with alerts.
- [ ] **F-2** Recurring payment and subscription detection.
- [ ] **F-3** Bill due reminders. Store due dates as epoch time, not raw strings.
- [ ] **F-4** Encrypted backup and restore. CSV export.
- [ ] **F-5** Bank statement import (CSV, PDF).
- [ ] **F-6** Optional notification listener for UPI apps and RCS bank messages.
- [ ] **F-7** Search and filters in Activity (date, account, category, amount).
- [ ] **F-8** Edit a transaction (date, amount, merchant, split).
- [ ] **F-9** Delete-profile UI and payment-account linking UI.
- [ ] **F-10** Home-screen widget with month spend.

Device checks for the user (no code):

- [ ] **D-1** Open App info → Permissions. Confirm SMS is allowed. If blocked, use the menu → "Allow restricted settings".
- [ ] **D-2** Set battery usage to Unrestricted. Enable Autostart if the phone has it.
- [ ] **D-3** Send 20+ real bank messages with digits redacted for task P3-2.

## 9. Appendices

### 9A. Parser regression corpus

Result column is the parser output at baseline `36b4681`. `\n` means a line break in the SMS.

Rows that must parse:

| ID | Sender | Body | Expect | Baseline |
|---|---|---|---|---|
| T1 | VM-HDFCBK | `Sent Rs.500.00\nFrom HDFC Bank A/C *1234\nTo SWIGGY\nOn 15/01/26\nRef 601512345678\nNot You?\nCall 18002586161/SMS BLOCK UPI to 7308080808` | DEBIT 500, HDFC Bank, 1234, Swiggy | FAIL not parsed |
| T2 | VM-HDFCBK | `Spent Rs.1299 On HDFC Bank Card 1234 At AMAZON PAY INDIA On 2026-01-15:14:22:10.Not You? To Block+Reissue Call 18002586161/SMS BLOCK CC 1234 to 7308080808` | DEBIT 1299, card, HDFC Bank, 1234, Amazon Pay India | FAIL merchant `7308080808`, instrument bank |
| T3 | VM-HDFCBK | `Credit Alert!\nRs.2500.00 credited to HDFC Bank A/c XX1234 on 15-01-26 from VPA rahul@okaxis (UPI 601598765432)` | CREDIT 2500, HDFC Bank, 1234, ref | FAIL no ref, merchant `Direct Credit` |
| T4 | VM-HDFCBK | `UPDATE: INR 1,500.00 debited from HDFC Bank XX1234 on 15-JAN-26. Info: ACH D- BAJAJFINANCE. Avl bal:INR 23,456.78` | DEBIT 1500, 1234, Bajajfinance | FAIL last-4 empty |
| T5 | VM-HDFCBK | `Update! INR 85,000.00 deposited in HDFC Bank A/c XX1234 on 31-JAN-26 for NEFT Cr-CITI0000001-ACME TECHNOLOGIES PVT LTD-SALARY JAN. Avl bal INR 1,02,345.67. Cheque deposits in A/C are subject to clearing` | CREDIT 85000, 1234, salary | FAIL merchant `Clearing` |
| T6 | JD-SBIUPI | `Dear UPI user A/C X1234 debited by 500.0 on date 15Jan26 trf to SWIGGY Refno 601512345678. If not u? call 1800111109. -SBI` | DEBIT 500, SBI, 1234, Swiggy | FAIL not parsed |
| T7 | JD-SBIUPI | `Dear SBI User, your A/c X1234-credited by Rs.5000 on 15Jan26 transfer from RAHUL KUMAR Ref No 601512345678 -SBI` | CREDIT 5000, SBI, 1234, Rahul Kumar | PASS |
| T8 | JM-SBICRD | `Dear Customer, transaction number 601512345678 for Rs.2000.00 by SBI Debit Card X1234 done at 12345678 on 15Jan26 at 10:30:45. Your updated available balance is Rs.15000.00. If not done by you, forward this SMS to 7400165218/ call 1800111109/9449112211 to block card. GOI helpline for cyber fraud 1930.` | DEBIT 2000, SBI, 1234, balance 15000 | FAIL not parsed |
| T9 | JM-SBICRD | `Rs.500.00 spent on your SBI Credit Card ending 5544 at SWIGGY on 15/01/26. Trxn. not done by you? Report at https://sbicard.com/Dispute` | DEBIT 500, card, 5544, Swiggy | FAIL merchant `You` |
| T10 | VM-ICICIB | `ICICI Bank Acct XX123 debited for Rs 450.00 on 15-Jan-26; SWIGGY credited. UPI:601512345678. Call 18002662 for dispute. SMS BLOCK 123 to 9215676766.` | DEBIT 450, ICICI Bank, 123, Swiggy, ref | FAIL merchant `9215676766`, no ref |
| T11 | VM-ICICIB | `INR 2,499.00 spent using ICICI Bank Card XX4321 on 15-Jan-26 on AMAZON. Avl Limit: INR 85,000.00. If not you, call 1800 2662/SMS BLOCK 4321 to 9215676766.` | DEBIT 2499, card, 4321, Amazon, credit 85000 | FAIL instrument bank, merchant, no credit |
| T12 | VM-ICICIB | `Dear Customer, Acct XX123 is credited with Rs 10,000.00 on 15-Jan-26 from RAHUL KUMAR. UPI:601598765432-ICICI Bank.` | CREDIT 10000, 123, Rahul Kumar, ref | FAIL no ref |
| T13 | AX-AXISBK | `INR 350.00 debited\nA/c no. XX1234\n15-01-26, 10:30:45\nUPI/P2M/601512345678/ZOMATO\nNot you? SMS BLOCKUPI Cust ID to 919951860002\nAxis Bank` | DEBIT 350, Axis Bank, 1234, Zomato, ref | FAIL no ref |
| T14 | AX-AXISBK | `INR 350.00 debited\nA/c no. XX1234\n15-01-26, 10:30:45\nUPI/P2A/601512345678/rahul@okhdfcbank\nNot you? SMS BLOCKUPI Cust ID to 919951860002\nAxis Bank` | DEBIT 350, Axis Bank, 1234 | FAIL bank `HDFC Bank` |
| T15 | AX-AXISBK | `Spent INR 799\nAxis Bank Card no. XX5678\n15-01-26 10:30:45 IST\nFLIPKART\nAvl Limit: INR 61201\nNot you? SMS BLOCK 5678 to 919951860002` | DEBIT 799, card, 5678, Flipkart, credit 61201 | FAIL merchant `919951860002`, no credit |
| T16 | VK-KOTAKB | `Sent Rs.250.00 from Kotak Bank AC X1234 to paytmqr281005050101@paytm on 15-01-26.UPI Ref 601512345678. Not you, https://kotak.com/KBANKT/Fraud` | DEBIT 250, Kotak Bank, 1234, ref | FAIL not parsed |
| T17 | VK-KOTAKB | `Received Rs.1000.00 in your Kotak Bank AC X1234 from rahul@okicici on 15-01-26.UPI Ref:601598765432.` | CREDIT 1000, Kotak Bank, 1234, ref | PASS (merchant `Direct Credit`) |
| T18 | VM-PNBSMS | `A/c XX1234 debited INR 500.00 Dt 15-01-26 10:30:45 thru UPI:601512345678.Bal INR 12345.67 Not u?Fwd this SMS to 9264092640 to block UPI.Download PNB ONE-PNB` | DEBIT 500, PNB, 1234, ref, balance | FAIL merchant `Block`, no ref |
| T19 | VM-BOBTXN | `Rs.500.00 Dr. from A/C XXXXXX1234 and Cr. to swiggy@ybl. Ref:601512345678. AvlBal:Rs12345.67(2026:01:15 10:30:45). Not you? Call 18005700/5000-BOB` | DEBIT 500, Bank of Baroda, 1234, Swiggy | FAIL not parsed |
| T20 | VM-CANBNK | `An amount of INR 500.00 has been DEBITED to your account XXX1234 on 15/01/2026 towards UPI. Total Avail.bal INR 12,345.67. - Canara Bank` | DEBIT 500, Canara Bank, 1234, balance | PASS (merchant `Upi`) |
| T21 | VM-UNIONB | `A/c *1234 Debited for Rs:500.00 on 15-01-2026 10:30:45 by Mob Bk ref no 601512345678 Avl Bal Rs:12345.67.If not you, Call 1800222243 -Union Bank of India` | DEBIT 500, Union Bank of India, 1234 | FAIL not parsed |
| T22 | VM-IDFCFB | `Your A/C XXXXXXX1234 is debited by INR 500.00 on 15/01/26 10:30. New Bal :INR 12345.67. Call us on 180010888 for dispute. Team IDFC FIRST Bank` | DEBIT 500, IDFC FIRST Bank, 1234 | FAIL merchant `Inr 500` |
| T23 | VM-INDUSB | `A/C *XX1234 debited by Rs 500.00 towards swiggy@icici. RRN:601512345678. Avl Bal:12345.67. Not you? Call 18602677777 - IndusInd Bank` | DEBIT 500, IndusInd Bank, 1234, Swiggy, ref | FAIL bank `ICICI Bank`, merchant `Rs 500` |
| T24 | VM-FEDBNK | `Rs 500.00 debited from your A/c XX1234 on 15JAN2026 10:30:45. via UPI to swiggy@icici.Ref No:601512345678. BAL-Rs.12345.67 -Federal Bank` | DEBIT 500, Federal Bank, 1234, Swiggy, Food | FAIL bank `ICICI Bank`, category Bills |
| T25 | VM-HDFCBK | `Rs.199.00 has been debited from your HDFC Bank Credit Card ending 1234 towards NETFLIX on 15-01-26 as per your Standing Instruction.` | DEBIT 199, card, 1234, Netflix | PASS |
| T26 | VM-XYZBNK | `Your A/c XX1234 has Avl Bal of Rs.12,345.67 after debit of Rs.500.00 on 15-01-26` | DEBIT 500, 1234, balance 12345.67 | FAIL not parsed |
| T27 | VM-HDFCBK | `Rs.840.00 spent on HDFC Bank Debit Card xx1234 at SAGAR RESTAURANT on 15-01-26. Avl bal: Rs.9,160.00` | DEBIT 840, bank, 1234, Sagar Restaurant | PASS |

Rows that must return `null`:

| ID | Sender | Body | Baseline |
|---|---|---|---|
| N1 | VM-HDFCBK | `123456 is OTP for txn of INR 4,999.00 at AMAZON on HDFC Bank card ending 1234. Valid till 10:35. Do not share OTP for security reasons.` | PASS |
| N2 | VM-SWIGGY | `Flat Rs.200 cashback on your next order with Swiggy! Use code TREAT. T&C apply` | FAIL refund 200 |
| N3 | VM-HDFCBK | `Your UPI transaction of Rs.500.00 to SWIGGY has failed. Amount if debited will be refunded within 3 working days. -HDFC Bank` | FAIL refund 500 |
| N4 | JM-SBICRD | `Txn of Rs.1,200.00 on your SBI Credit Card ending 5544 at FLIPKART was declined due to insufficient limit.` | PASS |
| N5 | VM-HDFCBK | `Your EMI of Rs.5,432.00 for Loan A/c XX9876 is due on 05-02-26. Please maintain sufficient balance in A/c XX1234. -HDFC Bank` | PASS |
| N6 | AD-HDFCBK | `Get a personal loan up to Rs.5,00,000 at 10.5% interest. Apply now: hdfcbk.io/xyz T&C` | PASS |
| N7 | VM-HDFCBK | `rahul@okaxis has requested Rs.500.00 from you. Approve in your UPI app to pay. Not you? Decline the request. -HDFC Bank` | PASS |
| N8 | VM-AIRTEL | `Recharge of Rs.299 is due. Get 2GB/day for 28 days. Pay now on Airtel Thanks app to stay connected.` | PASS |
| N9 | +919876543210 | `Bro I paid Rs 500 for the movie tickets, send me your share when you can` | FAIL expense 500 |

### 9B. Run the parser without the Android SDK

1. Create an empty folder outside the repo.
2. Copy into `src/main/kotlin/`: the whole `data/model/` folder, `parser/IndianBankSmsParser.kt`, `parser/ParsedTransaction.kt`, `engine/SmsFingerprintEngine.kt`, `engine/TransactionCorrelationEngine.kt`.
3. Create `settings.gradle.kts`:
   ```kotlin
   pluginManagement { repositories { gradlePluginPortal(); mavenCentral() } }
   rootProject.name = "harness"
   ```
4. Create `build.gradle.kts`:
   ```kotlin
   plugins { kotlin("jvm") version "2.3.20"; application }
   repositories { mavenCentral() }
   kotlin { jvmToolchain(21) }
   application { mainClass.set("HarnessKt") }
   ```
5. Create `src/main/kotlin/Harness.kt` with a `main()` that calls `IndianBankSmsParser.parse(sender, body)` for each row in 9A and prints the fields.
6. Run `gradle -q --no-daemon run`.
7. Re-copy the source files after every parser change.

## 10. Session log

Add one row per completed or rejected task.

| Date | Task ID | Commit | Note |
|---|---|---|---|
| 2026-11-29 | — | — | Review completed. Tracker created. No code changed. |
