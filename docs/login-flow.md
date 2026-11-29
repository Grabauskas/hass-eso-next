# How the ESO login / one-time-code flow works

ESO's portal (`mano.eso.lt`) requires a username/password login and then emails
a 6-digit one-time code (TFA) on every login. This integration automates that
flow. This document describes the moving parts so you can reason about failures.

## The flow

1. **Credential POST.** `ESOClient._start_credentials()` posts the username and
   password to `https://mano.eso.lt/?destination=/consumption`. ESO responds
   with either the consumption page (no TFA needed) or a TFA form
   (`gpc_tfa_login_auth_form`).
2. **Detect the challenge.** `FormParser` scans the response HTML for the form's
   `action`, `form_build_id`, and `form_id`. If the `form_id` is the TFA form,
   a pending login is stored (action URL + build id + timestamp).
3. **Obtain the code.**
   - *Auto mode:* `ImapCodeProvider.wait_for_code()` polls the configured
     mailbox over IMAP, searching for the newest message from `savitarna@eso.lt`
     with the expected subject, and extracts the 6-digit code with a regex.
   - *Manual mode:* the integration fires `eso_tfa_required` and raises a
     notification; you submit the code via `eso.submit_tfa_code`.
4. **Submit the code.** `ESOClient._submit_tfa()` posts the code to the TFA
   action URL. On success the session normally lands on the consumption page.
5. **Make sure we're on the consumption page.** ESO sometimes redirects a
   fresh login elsewhere, for example to its "confirm your contract
   notification contacts" page (`/contact-management/<id>/private`).
   `ESOClient._ensure_consumption_page()` then opens
   `https://mano.eso.lt/consumption` directly, which gets past that page
   (verified 2026-11-29). If ESO still won't serve the consumption form, login
   raises `ESOContactConfirmationNeeded` (log in at mano.eso.lt once and confirm
   the contacts) or `ESOLoginError` (wrong password / unknown page) instead of
   failing later in `fetch()` with "Not on the ESO consumption page".
6. **Fetch data.** `ESOClient.fetch_dataset()` posts to the Drupal AJAX endpoint
   and parses the returned datasets into `{timestamp: kWh}` maps, which
   `__init__.py` turns into Home Assistant long-term statistics.

## Timing & safety rails

- A pending TFA code is only valid for 15 minutes (`TFA_CODE_TTL`); submitting
  after that raises `TfaCodeNeeded` and you must start again.
- The IMAP poller only accepts emails newer than the moment login started
  (minus a small clock-skew allowance), so a stale code from a previous attempt
  is never reused.
- In auto mode, repeated failures raise a persistent notification after
  `notify_after_failures` consecutive failures and retry later.

## Module map

| Module            | Responsibility                                                          |
|-------------------|-------------------------------------------------------------------------|
| `eso_client.py`   | Login, TFA submission, data fetch + dataset parsing                     |
| `form_parser.py`  | Extract Drupal form fields from response HTML                           |
| `imap_client.py`  | Find and extract the one-time code from the mailbox                     |
| `__init__.py`     | HA wiring: config schema, services, schedule, config-entry setup        |
| `account.py`      | Per-account runtime: login, fetch, schedule, notify, statistics writes  |
| `config_flow.py`  | UI config flow: account setup, native TFA step, reauth, object subentries |

## UI config-flow sequences (config entries)

The same `ESOClient` login machine is used regardless of how the integration is
configured. The config flow (in `config_flow.py`) drives it differently
depending on whether IMAP details are provided.

### UI setup — with IMAP

```
User fills credentials + IMAP fields  →  step "user"
  │
  └─ config_flow calls ESOClient.login()
       │
       └─ ImapCodeProvider.wait_for_code() reads code automatically
            │
            └─ TFA submitted, session valid  →  entry created
```

The TFA step (`step "tfa"`) is skipped; setup completes in a single dialog.

### UI setup — without IMAP

```
User fills credentials only  →  step "user"
  │
  └─ config_flow calls ESOClient.start_login()
       │
       └─ ESO emails the code; flow advances to step "tfa"
            │
            User enters code in the UI  →  step "tfa"
              │
              └─ ESOClient.submit_code(code)  →  entry created
```

### Reauth — without IMAP

When a non-IMAP account's scheduled login finds no IMAP provider, the
integration calls `entry.async_start_reauth(hass)` directly. Home Assistant
shows a notification and marks the entry as requiring attention.

```
Scheduled login detects no IMAP provider
  │
  └─ EsoAccount.async_login_and_fetch calls entry.async_start_reauth(hass)
       │
       Home Assistant triggers reauth flow  →  step "reauth_confirm"
         │
         User confirms (or edits) the ESO password  →  ESOClient.start_login()
         │    (ESO emails a fresh code)
         │
         step "reauth_code"  →  User enters the emailed code
         │                        →  ESOClient.submit_code(code)
         │
         └─ Password change (if any) persisted; authenticated session injected
              into the live account; data fetched immediately via
              account.async_fetch_objects(now)
```

The password defaults to the stored one, so an account that only needs a fresh
code can submit `reauth_confirm` unchanged; a changed ESO password can be fixed
here without deleting the entry.

### Reconfigure — switching modes

The entry menu's **Reconfigure** step (`step "reconfigure"`) edits the stored ESO
password and IMAP settings of an existing entry. Filling the IMAP host keeps the
account in auto mode; **clearing the IMAP host removes the stored IMAP block**,
switching the account to manual/reauth mode (the next scheduled login then
triggers the reauth flow above). The username is fixed — it identifies the entry.

The abort key `reauth_successful` is shown only when the post-login fetch
actually succeeded. `reauth_failed` is shown if the login or fetch raises during
reauth. On the `reauth_code` step, a rejected code shows `invalid_code` and an
expired/lapsed code window shows `code_expired` after a fresh code is minted, so
the user is never trapped. The abort key `already_configured` prevents adding
the same ESO username twice via the UI.
