# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
where applicable.

## 1.1.5 — 2026-12-24

- Security: on multisite, only network administrators see why a test email or connection check failed. Site administrators get a generic notice, because the reason could reveal internal hosts. Single sites are unchanged.

## 1.1.4 — 2026-12-23

- Name the constants to define when Fluent SMTP keeps its credentials in `wp-config.php`. The import stored a `FLUENTMAIL_…` prefix that is never read, so the imported connection had no credentials.

## 1.1.3 — 2026-12-18

- Update affected Symfony components in the lock file to 8.1.15. Require patched HTTP client, mail transport and MIME components.

## 1.1.2 — 2026-11-28

- Update the locked Symfony components to 8.1.12 for the November 25 security advisories.

## 1.1.1 — 2026-11-23

- Security: failure reasons of a test email or connection check (Tools screen, `mailer:test`, `mailer:status --probe`) now also mask the connection's username, domain and tenant ID, not only the DSN, password and API keys.
- Security: on multisite, a site administrator whose site inherits the network settings no longer sees the network connection's error details when a test email fails; the Tools screen shows the generic failure notice instead.

## 1.1.0 — 2026-11-23

- New: `Validation\SmtpConnectionProbe::probe()` is now part of the [stable surface](docs/stability.md), so an extension with its own Tools screen can offer the connection check. The `checked` key of the returned health context is part of that promise.
- Fix: `TestEmailSender::sendWithFailureReason()` keeps the reason when an extension queued the failed attempt for a retry. Such a result counts as accepted, so the cause was dropped and `wp console mailer:test` printed only "queued"; it now adds the reason of the last attempt. The exit code stays `0`.

## 1.0.1 — 2026-11-23

- Translations: `languages/sympress-mailer.pot` is now generated with `wp i18n make-pot` instead of being edited by hand. Source references are correct again and the plugin header strings (description, author) are included; no existing string changed.

## 1.0.0 — 2026-11-23

- First stable release. No code changes since 0.7.1.
- From now on the public surface follows Semantic Versioning: hooks, the
  settings option and its secret format, the console commands, the
  extension-point interfaces, the value objects and the helpers extensions use
  only change incompatibly in a major release. See
  [Backward compatibility](docs/stability.md).
- Docs: new [hook reference](docs/hooks.md) and
  [1.0.0 release notes](docs/releases/1.0.0.md) with upgrade notes; README and
  development guide updated.

## 0.7.1 — 2026-11-23

- Fix: on multisite, uninstalling the plugin now checks every site in every network and every network on its own. Each saved setting is deleted exactly when its own "Delete Settings on Uninstall" option is on. Before, only the site the uninstall ran on was checked, so other sites that opted in kept their settings and encrypted credentials, and the network settings were deleted or kept depending on the main site's choice instead of the network's.

## 0.7.0 — 2026-11-23

- New: the General tab shows only the connection fields the selected provider uses, so picking Postmark no longer shows SMTP host, port or a tenant ID. The sender settings are always shown, and the DSN field whenever a DSN is stored, because it wins over the other fields. Hidden fields keep their values and are saved unchanged. Tick "Show all fields" to reach the rest, for example the SMTP fallback of an API provider; it is ticked automatically when the form comes back after a rejected save. Without JavaScript all fields are shown as before.

## 0.6.0 — 2026-11-23

- New: when the connection settings fail validation or the health check, the settings screen now shows the messages in an error notice on the same tab instead of a separate error page, and the General tab keeps what you entered, so only the wrong field needs fixing. Passwords, API keys, API secrets, DSNs and the other secret fields are never kept or shown again and have to be re-entered. Nothing is saved, as before. A failed import also returns to the Import tab with the reason.
- Fix: the remaining admin texts (the import notice, the provider documentation link, the tabs label and some option labels) are now translatable, and the Enabled/Disabled status is escaped.

## 0.5.1 — 2026-11-23

- Changed: the admin screens were split into separate classes (Settings and Tools). No behaviour change.

## 0.5.0 — 2026-11-22

- New: Tools > Site Health shows whether mail is actually delivered. It reports a critical issue when the settings cannot be read (for example because the encryption key is missing or changed), when "Do not send" is on in a production environment or when the connection fails validation, with the validation messages listed. A disabled mailer and "Do not send" outside production are reported as recommended improvements. Otherwise the test passes and names the provider. The test only validates the configuration, never connects to the mail server and never shows the DSN, username, password or API credentials.

## 0.4.0 — 2026-11-22

- New: `wp console mailer:test you@example.com` sends the test email from the command line, for deploy smoke tests, CI and servers without admin access. It prints whether the mail was sent, suppressed by "Do not send" or queued, and on failure the reason with credentials replaced by `***`. It exits with 0 when the mail was accepted, 1 when it failed and 2 for an invalid address, in which case nothing is sent.
- New: `wp console mailer:status` shows the delivery configuration as seen at runtime (enabled, Do not send, provider, secret source, From address and force flags) and whether it is valid. `--probe` also runs the SMTP connection check. The DSN, username, password and API credentials are never printed. It exits with 1 when the settings cannot be read, for example because the encryption key is missing, when validation fails or when the probe fails.
- Dependencies: `symfony/console` is a direct requirement (already installed through `sympress/kernel`).

## 0.3.0 — 2026-11-22

- New: a "Check Connection" button on the Tools screen connects to the SMTP server, negotiates TLS and logs in with the saved credentials, then disconnects without sending mail. A wrong host, port, TLS mode or password now shows up without a test email. The check gives up after about 10 seconds, and credentials in the error message are replaced by `***`. API, native, sendmail and failover connections cannot be checked this way; the screen says so and suggests a test email instead.
- The check runs only on demand. Saving the settings still only validates the configuration, so an unreachable SMTP server never blocks saving.

## 0.2.0 — 2026-11-22

- New: the `sympress_mailer_delivery_failed` action fires when a mail cannot be delivered and receives the log ID, the caught exception, the `WordPressMail` and the connection. The exception may contain provider or server response text, so treat it as sensitive. The `wp_mail_failed` message stays generic.
- New: a failed test email on the Tools screen now shows the reason, for example "Test email failed: Connection could not be established with host …". Passwords, API keys, API secrets and DSNs are replaced by `***` before the reason is displayed.
- The test email notices are now translatable.

## 0.1.11 — 2026-11-22

- Fix: an invalid recipient address in To, Cc, Bcc, Reply-To or the forward addresses no longer makes the whole mail fail. As in WordPress core, the invalid address is skipped and the mail is sent to the remaining recipients; it still fails when no valid recipient is left. Each skipped address fires the new `sympress_mailer_recipient_skipped` action.

## 0.1.10 — 2026-11-22

- Fix: mails with a `Sender`, `Date` or `Return-Path` header in `wp_mail()` are delivered again instead of being lost. These headers are now applied as real sender, date and return path; a configured return path still takes precedence over the header, and a value that cannot be parsed is skipped.
- Fix: a custom header with a malformed name (for example an empty name or one containing spaces) is skipped instead of aborting the whole mail, as in WordPress core.

## 0.1.9 — 2026-11-16

- Security: API endpoint overrides for the built-in API providers (Cloudflare, ToSend, SMTP2GO, Pepipost, ZeptoMail/TransMail) must use `https://` and resolve to a public address. Loopback, private, link-local and reserved targets fail validation and are blocked again at send time, including after redirects and DNS changes.
- Security: SMTP connections with a password fail validation when neither SSL encryption nor Auto TLS is enabled, because the credentials would be sent in plaintext.
- Security: the attachment policy now also blocks hidden files and directories (`.env`, `.git`, `.ssh` …), `auth.json`, `debug.log`, SSH private keys and `/var/log`.
- Dependencies: `symfony/http-foundation` is a direct requirement (already installed through `sympress/kernel`); build-only `fast-uri` updated to 3.1.9.
- CI: pin `sympress/workflows` to v1.3.2.

## 0.1.8 — 2026-11-15

- Security: credentials from an external secret source (`env`, `wp_config`, `config`) are only sent to a destination from that same source. When a password, API key, API secret or DSN comes from there, the DSN, host, port, encryption, Auto TLS and Verify TLS Peer settings are read from it too and form values are ignored, so an administrator can no longer redirect the server-wide credentials to their own host. Missing values fall back to the provider's built-in host or API endpoint.
- **Behaviour change:** setups that keep the password or API key in the environment but the host, port or DSN in the settings form must now define them externally as well, for example `SYMPRESS_MAILER_PRIMARY_HOST` and `SYMPRESS_MAILER_PRIMARY_PORT`. Other SMTP and Symfony DSN connections fail validation until they do; named SMTP and API providers use their default host or endpoint.

## 0.1.7 — 2026-11-15

- Security: reject the sendmail `command` option in mail DSNs. Administrators could previously run shell commands through a crafted DSN; such DSNs now fail validation and are refused at send time.

## 0.1.6 — 2026-11-06

- Use the Symfony 8.1.11 security patches released on November 4.

## 0.1.5 — 2026-10-09

- Add a separate optional native HTTP record/replay suite for synthetic ToSend and SMTP2GO exchanges, including missing-record and network-fallback checks. Existing payload and error unit tests remain in normal QA.
- Keep stable Symfony 8.1 dependencies; the native recorder suite requires the forthcoming 8.2 API and reports its absence explicitly.

## 0.1.4 — 2026-10-06

- Request synchronous SMTP2GO processing and validate recipient acceptance counts.
- Reject an HTTP 200 response with no accepted recipients; preserve ambiguous or partial outcomes for reconciliation rather than reporting success.
- Prefer SMTP2GO's message identifier over its request identifier.

## 0.1.3 — 2026-10-03

- Reserve the internal diagnostic header case-insensitively so caller-supplied
  headers cannot spoof or duplicate the durable message log ID.
- Update the TypeScript loader to remove high build-tool advisories.

## 0.1.2 — 2026-10-02

- Runtime delivery inherits network configuration when the site has no override. Changing provider or host clears preserved credentials. The production asset toolchain is rebuilt with a peer-compatible dependency graph and zero npm audit findings.

- Encrypt option credentials by default, migrate legacy values with conditional writes, and fail closed on missing/rotated keys.
- Hide secrets in admin forms, preserve blank fields, add explicit clearing and authorized network scope.
- Preserve native mail filters/actions, header envelopes and embedded images; remove source headers and add translation templates.
- Add real WordPress/Multisite integration tests and CI; default new settings to no diagnostic body retention.

- Initial SymPress Mailer package documentation.
