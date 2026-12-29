<!-- Synced from the private Syntalume source repo. Run `npm run docs:sync` before every release. -->

# Diagnostics, Feedback, and Reviews

Reviews are optional. Syntalume welcomes honest feedback, never asks for a particular rating and never posts on your behalf.

## Feedback invitations in 0.15.1

During a trial or paid subscription, you may see a small, non-blocking invitation
after using a Syntalume theme on seven distinct days. The days can be spread
out. Each day starts at midnight UTC. Leaving an editor open and idle does
not count. VS Code counts keyboard or mouse selections in the focused editor.
JetBrains counts mouse clicks or cursor movement from your input in the
focused editor. Remote and browser VS Code hosts skip automatic invitations.

- **Leave a review** shows the marketplace link for your editor.
- **Send feedback** shows the link to the public GitHub issue tracker.
- **Don’t ask again** stops invitations on this installation. You can still
  open the review and support links yourself.

Choosing any of these actions ends the invitations, even if you cancel the
link preview. Only open a link if you want to continue. Reviews and issues
are public, so leave out private code, license keys and personal details.

If you close the invitation without choosing an action, you may get one
follow-up during an active trial, after 21 or 22 days have elapsed. It must
be at least seven UTC days since the first invitation. Paid users receive no
follow-up. Invitations stop before day 23 of a trial and skip days when you
see a trial reminder. Choosing **Dismiss reminders** also stops invitations.

In VS Code, opening **Feedback options** in Studio already counts as a
response. Turn off **Local Usage Counters** to clear the active-day count
and prevent automatic invitations. In JetBrains, the new invitation replaces
the day 14 feedback offer. You can also visit
[JetBrains Marketplace reviews](https://plugins.jetbrains.com/plugin/32762-syntalume-theme/reviews)
or the [support hub](https://github.com/syntalume/syntalume-support/issues)
at any time.

## Copy sanitized diagnostics

Run:

```text
Syntalume: Copy Support Diagnostics
```

The confirmation preview shows the exact payload before anything is copied. It
includes the Syntalume and editor versions, desktop/web host,
workspace trust state, URI schemes, active themes and icons, and Syntalume Tune,
Rhythm, and Environment Guard settings. It excludes file paths, project names,
source code, secrets, Kubernetes context names, Terraform workspace names, and
git branch names.

Nothing is transmitted. After copying, you may choose to open a public issue;
Syntalume shows the exact issue URL before opening it, and you paste only what
you want to share.

## Focused request paths

These commands show the exact public, prefilled GitHub URL before opening an
issue that you can inspect and edit before submitting:

```text
Syntalume: Report Visual Theme Bug
Syntalume: Request Missing Icon
Syntalume: Request Language Coverage
```

`Request Missing Icon` first asks for the filename, extension, folder, or language.
`Request Language Coverage` first asks for the language or framework. The
answers stay local until the prefilled issue opens in your browser, and GitHub
submits nothing until you choose **Submit new issue**.

## Share a setup or leave a review

```text
Syntalume: Copy Shareable Setup
Syntalume: Review Syntalume
```

Copy Shareable Setup previews and then copies a small JSON object containing only the
active Syntalume theme/icon choices and optional Tune, Rhythm, and Guard state.
Review Syntalume previews the exact review URL before you choose whether to
open it. VS Code opens the VS Code Marketplace review page. VSCodium,
code-server and other Open VSX-based hosts use the Open VSX review page.

The Setup Dashboard and Syntalume menu also show a review shortcut after
you use Tune, apply a shared profile, set up an Icon Studio preset, change
an accessibility status axis, apply a font pairing, repair contrast, export
a terminal theme or assign a project theme. These feature counts stay on
your device. Set `auralis.localUsageCounters.enabled` to false to disable
and clear them. You can still use the review command.
