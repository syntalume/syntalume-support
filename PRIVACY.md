<!-- Synced from the private Syntalume source repo. Run `npm run docs:sync` before every release. -->

# Privacy

Syntalume is local-first. Themes and icons load as editor assets, and the
runtime sends no passive usage analytics.

## Operator and data practices

Syntalume is a DBA of Mbanwi Ventures LLC. Contact support@syntalume.dev for
privacy questions, access, correction or deletion requests. Do not send license
keys or payment-card details in support messages.

No source code, filenames, workspace paths, repository names, environment labels,
editor settings or diagnostics are uploaded for licensing. There is no analytics
SDK, advertising tracker, automatic crash reporter or passive feedback submission.

An optional local trial study is available before starting a trial. You can join in Syntalume Studio on VS Code desktop or through Tools → Syntalume Trial Study in JetBrains. It starts off. Joining is separate from starting a trial or purchasing a subscription.

For 30 days from consent, the editor can record the study start, release version, a later trial start and whether you selected a theme, clicked Subscribe, activated a paid key or returned on trial days 7 and 14. VS Code also records local setup and feature milestones and requires editor telemetry permission. Earlier local records stay local and cannot be exported through this study.

Nothing is uploaded. You can review the finished report and choose Copy report. The clipboard receives only the editor family, starting version, UTC week of consent and six results. No license key, installation identifier, project data or exact time goes into the report. Clipboard history or sync may retain copies. Turn off and clear removes the local study data. In VS Code, disabling editor telemetry also clears that data. Clearing the study does not affect your license or erase a copy you already made.

## License verification

Choose Start Trial in the editor to unlock all nine themes and tools for 30 days. Closing the welcome message leaves the trial unstarted. Existing trial deadlines stay unchanged. After the trial, you need an active subscription to continue. The trial is local and requires no payment details or network request.
Paid licenses require activation and periodic online validation with Polar at
`https://api.polar.sh/v1/customer-portal/license-keys/`.

Activation sends your license key, Syntalume's Polar organization identifier and
a random installation label. Validation and deactivation also use Polar's
activation identifier. Polar receives ordinary connection information such as
an IP address. Validation occurs in the background while a paid key is stored. A secure local
record of successful verification permits up to 72 hours of access during
temporary connection or service failures, never beyond the known license
expiry. Once grace ends, interactive and background features pause; unavailable
verification alone does not replace your selected appearance. Confirmed
expiration or revocation stops licensed features. Appearance
selections replaced during enforcement are retained for safe restoration when
access returns; later manual changes take precedence. Source files are not modified.

Keys and activation records use VS Code SecretStorage or the JetBrains password
store. Protection depends on the editor, operating system and selected backend.
A local trial record and secure-store backup retain the start, expiry and last
observed time. Secret storage also retains the earliest known notice timestamp
so migration between connected hosts cannot restart the period. Cached paid
verification retains the verified license and
activation identity, verification time and expiry; it contains no project data. Local lock/intent files contain random coordination identifiers,
not keys. Remote native VS Code hosts use a durable random installation scope.
Theme and Companion share one license within the same JetBrains IDE.

Polar hosts checkout, authentication, receipts, license delivery and the customer
portal. Mbanwi Ventures LLC can access customer, order, subscription and license
information needed for fulfillment and support. See [Polar's Privacy Policy](https://polar.sh/legal/privacy-policy).
Financial records may need to be retained for legal and accounting obligations.
Syntalume's static website does not collect card details, login codes or keys.
Local records remain until removed through editor/storage controls. Uninstalling
is not cancellation; manage renewal and activations in the [customer portal](https://polar.sh/syntalume/portal).

Native remote hosts connected to the same VS Code UI installation share the
local 30-day period; existing host-specific periods use the earliest known
dates. Paid activation slots remain separate per installation. This is not a
universal account-level trial across different machines or editor products.

## Local data

Syntalume may keep the following data in the editor's extension storage, within
the editor installation and its configured storage:

- Settings and exact-reset ownership records for features you explicitly
  apply, including a local sequence of Syntalume setting changes used only to
  unwind interleaved features during General Reset.
- Draft Icon Studio presets and saved Tune/profile choices.
- Your license and trial records described above. Older signed keys are verified locally.
- Eight local feature counters are enabled by default. They count Tune and shared
  profile applications, Icon Studio applications, accessibility axis changes,
  terminal exports, contrast repairs, font pairings and project theme assignments.
  Studio shows the Tune and shared profile counts. The combined count determines
  whether a review link appears. These counters are separate from opt-in journey measurement.
- The optional JetBrains Companion stores its local choices and exact-reset
  ownership in JetBrains application/project metadata. It does not edit source
  files or transmit that metadata.

The eight feature counters contain no timestamps, project or workspace identifiers, paths,
labels, or setting values. They are never transmitted. You can disable and
clear them from the Setup Dashboard or clear them with
`Syntalume: Reset Syntalume Settings`.

Edit Heatmap data stays in memory for the current session. Environment Guard
derives a severity locally from the active Git branch, Kubernetes context, and
Terraform workspace marker in `.terraform/environment`, but stores only bounded
configuration and a short-lived hash
for a signal-specific snooze—not the raw label.

## Local tools and files

- Blame Ghosts invokes local `git blame` only when enabled, in a trusted local
  workspace, after cursor movement settles.
- Doctor checks only whether documented optional command-line tools are
  available; it does not run them against source files.
- Export, profile, accessibility, and port commands write only to a location
  you choose or to Syntalume-owned editor settings.
- On desktop, applying arbitrary Icon Studio controls regenerates only the
  packaged `auralis-icons-studio` manifest and its extension-owned SVG copies;
  it never writes into a project. Native hosts use their own writable extension storage.
- Browser-only extension hosts such as vscode.dev/github.dev are outside the paid release. Native remote hosts require persistent writable storage.

## User-initiated links and feedback

When you open a checkout link, Polar receives fixed labels identifying the editor or website and where you chose to view plans. Website links may also include an approved campaign and referring channel. Polar can associate those labels with checkout sessions, orders and subscriptions. The labels contain no license key, installation ID, project data, theme selection or trial dates. Syntalume does not save campaign labels in cookies or local storage.

A trial reminder can mention the name of a bundled theme in use. The name
stays in the editor. VS Code stores locally whether you opened Feedback options.

Feedback is optional. You can preview the review or support link before
opening it. Syntalume never opens it or submits anything automatically.
The destination's privacy terms apply when you visit it.

### Feedback invitations in 0.15.1

VS Code desktop and JetBrains can invite trial and paid users to share
feedback after seven days of active use. With a bundled theme selected,
Syntalume checks for interaction in the focused editor. It keeps a count
capped at seven and the most recent UTC day on this device. It saves no
keystrokes, cursor locations, file contents, theme names, identifiers or
history of individual sessions for this purpose. Remote and browser VS Code
hosts skip this check.

During a trial, the UTC day of the first invitation replaces the count.
Closing it without choosing an action allows one follow-up on trial day
21 or 22, at least seven UTC days later. After the final invitation or
any action, the editor keeps a completion or opt-out marker. The invitation
feature stores no rating or feedback. Its records stay on the device,
separate from the optional trial study and licensing records.

Choose **Don’t ask again** or **Dismiss reminders** to stop invitations.
In VS Code, disabling Local Usage Counters or resetting Syntalume settings
clears the active-day count and preserves your opt-out. You can still use
the manual review and support links.

## Questions

For privacy questions that do not contain sensitive information, use the
[public Syntalume support hub](https://github.com/syntalume/syntalume-support).
Report suspected security vulnerabilities through the private publisher
contact path described in [SECURITY.md](SECURITY.md).
