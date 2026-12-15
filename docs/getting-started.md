<!-- Synced from the private Syntalume source repo. Run `npm run docs:sync` before every release. -->

# Getting Started

## Trial and subscription

Choose Start Trial in the editor to unlock all nine themes and tools for 30 days. Closing the welcome message leaves the trial unstarted. Existing trial deadlines stay unchanged. After the trial, you need an active subscription to continue. No payment details are required. To keep Pro after the trial, choose an annual subscription at $9 for 1 activation, $12 for 3, or $20
for 6, plus applicable tax. Checkout charges immediately and renews yearly until
canceled. It does not add a second trial.

An activation is an editor installation; multiple editors or remote hosts may
use separate slots. Theme and Companion share one slot within the same JetBrains
IDE. Activate via **Syntalume: Activate License** in VS Code-compatible editors,
or **Tools → Syntalume License** in JetBrains. Recover keys, deactivate old
installations and cancel renewal in the [customer portal](https://polar.sh/syntalume/portal).

Paid licenses require online activation and periodic validation after consent.
Temporary connection or service failures retain previously verified access for
up to 72 hours, never beyond the known license expiry. When grace ends while
verification is unavailable, interactive and background features pause but the
selected appearance remains. Confirmed expiration or
revocation stops licensed features. Appearance replaced during enforcement is
restored when access returns only if you have not changed it yourself. Browser-only hosts such as
vscode.dev/github.dev are not supported by this paid release. Read the
[licensing details](https://syntalume.dev/legal/licensing) and
[30-day first-purchase refund policy](https://syntalume.dev/legal/refunds).

Native remote hosts connected to the same VS Code UI installation share the
local 30-day period; existing host-specific periods use the earliest known
dates. Paid activation slots remain separate per installation. This is not a
universal account-level trial across different machines or editor products.

## VS Code Marketplace

1. Open VS Code.
2. Open Extensions.
3. Search for `Syntalume` and select the extension published by Syntalume.
4. Install the extension with ID `auralis-labs.auralis-theme-system`.

Canonical listing:

- https://marketplace.visualstudio.com/items?itemName=auralis-labs.auralis-theme-system

The publisher ID and extension ID are the durable identity. Use them to avoid
confusing Syntalume with similarly named extensions.

## Open VSX and VS Code-compatible editors

Syntalume is also published under the same publisher and extension IDs on Open
VSX:

- https://open-vsx.org/extension/auralis-labs/auralis-theme-system

Use that listing for editors whose built-in extension browser uses Open VSX.
The release workflow verifies the canonical registry version after publishing;
search-engine result pages are not used as release evidence.

## JetBrains IDEs

The public, approved Syntalume Theme listing for JetBrains IDEs is:

- https://plugins.jetbrains.com/plugin/32762-syntalume-theme

After installation, open **Tools → Syntalume License**. Choose **Start Pro trial** for 30 days of access or **License options → Activate License** if you already subscribe. After you start a trial in 0.15.0 or later, select **Choose theme**. You can always find your palette under **Settings → Appearance & Behavior → Appearance**. In Theme 0.14.0 and later, **Tools → Syntalume Companion** explains compatibility and shared access.

The standalone theme plugin carries all nine palettes, editor schemes,
Islands-aware surfaces, and Syntalume icon substitutions with its own small licensing runtime. It does not require Companion. Syntalume Companion is a separate optional plugin
for shared profiles, project identity, Rhythm, and Environment Guard; keeping
the two products separate means users who want only a theme install only a
theme. Companion’s shared-profile review can also apply supported comfort, syntax,
bracket, and density choices through a separately owned editor scheme; every
change is previewed first, and unsupported Look and Feel fields are identified
without approximation.

## Local VSIX

```bash
npm run package
code --install-extension auralis-theme-system-*.vsix --force
```

Reload VS Code after installing a local package.

## Installation Is Non-Intrusive

Installing Syntalume does not automatically apply a theme or profile. Opening the welcome message leaves your trial unstarted. If access later expires, selected Syntalume appearance can fall back to editor defaults, with your selection retained for safe restoration after reactivation. To apply it, run:

```text
Syntalume: Apply Recommended Experience
```

or use the walkthrough buttons or the Setup Dashboard. Every write is a normal,
visible VS Code setting. Ownership-aware surfaces such as Complete Experience,
tooling, theme/icon commands, Tune, Icon Studio, project/accent customization,
and Syntalume Type restore only their unchanged writes or individually owned
object keys; later manual edits and unrelated additions win.

## First Setup

In VS Code with Syntalume 0.14.0 or later, open the Command Palette and run **Syntalume: Open Setup Dashboard**.

1. Compare all nine themes on the same sample in Studio. In 0.15.0 and later, switch between TypeScript, Kubernetes YAML and Terraform. Previewing leaves your trial and settings unchanged.
2. Choose **Start 30-day trial** and confirm **Start Trial**, or choose **Activate license** if you already subscribe. To recover a key, open [My license](https://syntalume.dev/account) with your checkout email.
3. If the review did not open after you started your trial, select a palette and choose **Review & apply theme** to see the settings that will change. Check the icon choices before confirming.

For a complete preset, **Syntalume: Apply Recommended Experience** applies Botanica, file and product icons, bracket guides, semantic highlighting and the balanced infrastructure profile.

To pick a different profile, run:

```text
Syntalume: Apply Complete Experience
```

Choose the profile closest to how you work. Syntalume applies the color theme, file icons, product icons, bracket guides, minimap behavior, semantic highlighting, and optional ambience settings together.

For infrastructure projects, also run:

```text
Syntalume: Setup Terraform Tooling
Syntalume: Setup YAML and Kubernetes Tooling
Syntalume: Run Doctor (Check Setup)
```

These commands write normal VS Code settings and offer companion extensions. They do not bundle Terraform, TFLint, Prettier, ESLint, or the Red Hat YAML language server.
