# Google Play Development Agent Skill

![Google Play Development agent skill: Release + Signing, Billing + Integrity, Screenshots + APIs](.github/readme-banner.png)

Gives Claude Code, Codex and other coding agents a Google Play reference for Android apps: app signing and App Bundles, Play Billing and subscriptions, Play Integrity, asset and feature delivery, in-app reviews and updates, the Engage SDK and the Developer APIs. It also includes a store listing screenshot checker that audits phone, tablet, desktop and Android XR sets against saved Play Console limits.

## Install

These commands make a skills folder, copy this skill into it, and link it into the folders Claude Code and Codex load skills from. Linking saves storage space: every agent and project uses the one copy in the skills folder instead of keeping a duplicate of its own, and an update to that copy reaches all of them. The example keeps the skills folder at `D:\dev\SKILLS` on Windows and `~/dev/SKILLS` on Linux, and names it with an environment variable, `DEVSKILLS`; any folder works. Copying the repository needs [Git](https://git-scm.com/downloads).

<details>
<summary>Windows directions - expand for commands</summary>

These commands run in PowerShell.

[`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py), from the skill-drafting skill, does every step in this section in one run. It needs Python 3.12 or newer and Git. It prints each step as it goes; without `--apply` it prints the plan and changes nothing.

This downloads `install_skill.py` into the current folder:

```powershell
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py" -OutFile install_skill.py
```

This installs the skill: it saves `DEVSKILLS` as `D:\dev\SKILLS` for your Windows account when it is not saved yet, makes the folders, copies the repository into `SKILLS\google-play-development` and links it into `~/.claude/skills` and `~/.agents/skills`. Open a new terminal afterwards so it has `DEVSKILLS`:

```powershell
python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-google-play-development --skills-root "D:\dev\SKILLS" --apply
```

To run each step yourself instead:

This saves `DEVSKILLS` for your Windows account, so every terminal opened from now on has it:

```powershell
setx DEVSKILLS "D:\dev\SKILLS"
```

This sets `DEVSKILLS` in the current terminal too, since `setx` reaches only terminals opened afterwards:

```powershell
$env:DEVSKILLS = "D:\dev\SKILLS"
```

This makes the `dev` folder on drive D:, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "D:\dev"
```

This makes the `SKILLS` folder inside `dev`, at the path `DEVSKILLS` holds:

```powershell
New-Item -ItemType Directory -Force -Path $env:DEVSKILLS
```

This copies the skill's repository into a folder of the skill's own name, `google-play-development`, without the repository's `AI-SKILL-` prefix:

```powershell
git clone https://github.com/LevyBytes/AI-SKILL-google-play-development "$env:DEVSKILLS\google-play-development"
```

Linking takes four commands, which make the agents' skills folders and link the skill into them. [`link_skills.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/link_skills.py), from the skill-drafting skill, does all four in one run, and these two commands use it instead.

This copies the skill-drafting skill, which holds the script, into `SKILLS` the same way:

```powershell
git clone https://github.com/LevyBytes/AI-skill-drafting "$env:DEVSKILLS\skill-drafting"
```

This links the skill into `~/.claude/skills` and `~/.agents/skills`, making either folder when it is missing. The script reads the skills folder from `DEVSKILLS`, needs Python 3.12 or newer, and links every skill in `SKILLS` when `--skill` is left out:

```powershell
python "$env:DEVSKILLS\skill-drafting\scripts\link_skills.py" --skill google-play-development --apply
```

Without the script, these four commands do the same by hand:

This makes Claude Code's personal skills folder, `~/.claude/skills`, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
```

This links the skill into it as a directory junction, a Windows folder link that needs no administrator rights, so Claude Code loads the copy in `SKILLS`:

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\skills\google-play-development" -Target "$env:DEVSKILLS\google-play-development"
```

This makes Codex's personal skills folder, `~/.agents/skills`, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
```

This links the skill into it the same way, so Codex loads the same copy:

```powershell
New-Item -ItemType Junction -Path "$HOME\.agents\skills\google-play-development" -Target "$env:DEVSKILLS\google-play-development"
```

</details>

<details>
<summary>Linux directions - expand for commands</summary>

These commands run in bash.

[`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py), from the skill-drafting skill, does every step in this section in one run. It needs Python 3.12 or newer and Git. It prints each step as it goes; without `--apply` it prints the plan and changes nothing.

This downloads `install_skill.py` into the current folder:

```sh
curl -fsSLO https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py
```

This installs the skill: it saves `DEVSKILLS` as `~/dev/SKILLS` in your shell's startup file when it is not saved yet, makes the folders, copies the repository into `SKILLS/google-play-development` and links it into `~/.claude/skills` and `~/.agents/skills`. Open a new terminal afterwards so it has `DEVSKILLS`:

```sh
python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-google-play-development --skills-root ~/dev/SKILLS --apply
```

To run each step yourself instead:

This saves `DEVSKILLS` in `~/.bashrc`, so every terminal opened from now on has it:

```sh
echo 'export DEVSKILLS="$HOME/dev/SKILLS"' >> ~/.bashrc
```

This sets `DEVSKILLS` in the current terminal too, since bash reads `~/.bashrc` only when a terminal starts:

```sh
export DEVSKILLS="$HOME/dev/SKILLS"
```

This makes the `dev` folder in your home folder, and changes nothing if it already exists:

```sh
mkdir -p ~/dev
```

This makes the `SKILLS` folder inside `dev`, at the path `DEVSKILLS` holds:

```sh
mkdir -p "$DEVSKILLS"
```

This copies the skill's repository into a folder of the skill's own name, `google-play-development`, without the repository's `AI-SKILL-` prefix:

```sh
git clone https://github.com/LevyBytes/AI-SKILL-google-play-development "$DEVSKILLS/google-play-development"
```

Linking takes four commands, which make the agents' skills folders and link the skill into them. [`link_skills.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/link_skills.py), from the skill-drafting skill, does all four in one run, and these two commands use it instead.

This copies the skill-drafting skill, which holds the script, into `SKILLS` the same way:

```sh
git clone https://github.com/LevyBytes/AI-skill-drafting "$DEVSKILLS/skill-drafting"
```

This links the skill into `~/.claude/skills` and `~/.agents/skills`, making either folder when it is missing. The script reads the skills folder from `DEVSKILLS`, needs Python 3.12 or newer, and links every skill in `SKILLS` when `--skill` is left out:

```sh
python3 "$DEVSKILLS/skill-drafting/scripts/link_skills.py" --skill google-play-development --apply
```

Without the script, these four commands do the same by hand:

This makes Claude Code's personal skills folder, `~/.claude/skills`, and changes nothing if it already exists:

```sh
mkdir -p ~/.claude/skills
```

This links the skill into it as a symbolic link, so Claude Code loads the copy in `SKILLS`:

```sh
ln -s "$DEVSKILLS/google-play-development" ~/.claude/skills/google-play-development
```

This makes Codex's personal skills folder, `~/.agents/skills`, and changes nothing if it already exists:

```sh
mkdir -p ~/.agents/skills
```

This links the skill into it the same way, so Codex loads the same copy:

```sh
ln -s "$DEVSKILLS/google-play-development" ~/.agents/skills/google-play-development
```

</details>

## Use

Ask your agent about Google Play as usual; it loads the skill when a task matches. You can also call it by name with `/google-play-development` in Claude Code or `$google-play-development` in Codex.

- "What happens if my app doesn't acknowledge a Play Billing purchase within three days?"
- "What does `MEETS_DEVICE_INTEGRITY` mean in a Play Integrity device verdict?"
- "When should I use a flexible in-app update instead of an immediate one?"
- "Check my phone and tablet screenshots against the Play Console limits with the bundled tool."

## What's inside

| Area | Pages | Covers |
| --- | ---: | --- |
| [Release preparation and signing](references/release/index.md) | 30 | Signing keys, version identifiers, uploading and testing Android App Bundles |
| [Play Billing](references/billing/index.md) | 202 | Products, purchases and acknowledgement, subscriptions, billing backends, purchase history, billing UX, library migrations, alternative billing programs |
| [Play Integrity](references/integrity/index.md) | 87 | Integrity requests, verdicts, server-side verification, error handling, remediation |
| [Library selection and delivery](references/delivery/index.md) | 52 | Play Core library choice, asset packs, feature modules, migrating from the monolithic library |
| [In-app reviews](references/in-app-reviews/index.md) | 10 | Review prompts, eligibility, UI rules, quotas, testing limits |
| [In-app updates](references/in-app-updates/index.md) | 22 | Flexible and immediate updates, priority and staleness, completion |
| [Install prompts](references/install-prompts/index.md) | 3 | Offering installation on another eligible device |
| [Engage SDK](references/engage/index.md) | 197 | Recommendations and continuation content for watch, listen, read, shopping, food, health, social and travel apps, Google TV entitlements |
| [Developer APIs](references/automation/index.md) | 2 | Choosing publishing, monetization, reporting, review-reply, permissions and voided-purchase APIs |
| Store listing screenshots: [requirements](references/screenshot-requirements.md), [source rendering](references/source-rendering.md), [localized content](references/localized-content.md), [manifest contract](references/manifest-contract.md), [validation commands](references/validation-commands.md), [validation failures](references/validation-failures.md), [review and delivery](references/review-and-delivery.md) | 7 | Categories, sizes and byte limits, capturing at final resolution, approved localized copy, the view, language and category matrix, checks and failure diagnosis |

| Tool | What it does |
| --- | --- |
| [`scripts/store-listing-screenshots/`](scripts/store-listing-screenshots/README.md) | `play_assets.py` prints the saved `play-console-v1` limits (`guide`), a starter manifest (`template`), and audits a manifest and its images (`check`, with `--complete` for per-category minimum counts). It decodes and inspects images; it does not render, resize or upload them, and has no credentials. Python 3.10 or later; Pillow 10.4 or later for image checks. 19 fixture tests. |
| [`evals/`](evals/EVALS.md) | Twenty activation cases and instructions that keep file checks separate from model and device testing |

The saved preset records Play Console limits at one point in time; a pass does not prove current Google acceptance, and public XR guidance differs. Program eligibility, deadlines and rollout requirements change, so the live Android Developers documentation is the source for those.

## When agents load this skill

Use when developing or releasing Android apps through Google Play: app signing, Android App Bundles, Play Billing and subscriptions, alternative-payment programs, Play Integrity, asset and feature delivery, in-app reviews, updates and install prompts, Engage content integrations or Developer API automation; or preparing, localizing, validating or troubleshooting store listing screenshots and manifests for phones, tablets, desktop or Android XR. Not for general Android UI development, unrelated Google APIs or claiming Console acceptance from a saved screenshot preset.

## The work behind the references

Technical references adapt and reorganize Android Developers documentation, preserve version-specific contracts and link complete long examples upstream. The screenshot tools keep approved copy, source-render evidence and batch and complete-set counts separate, so a passing batch is not mistaken for a complete listing.

Java and OpenJDK are trademarks or registered trademarks of Oracle and/or its affiliates.

## Contributing

Pull requests are accepted from approved contributors only. To propose a fix or a feature, first open an issue that describes the change your pull request would make, such as a Play Billing page that is out of date or a screenshot limit that changed, and the Google documentation it should match. The maintainer reviews the issue and your GitHub account, then approves or declines. New maintainers are approved the same way. See [CONTRIBUTING](.github/CONTRIBUTING.md).

## Sources and license

Skill reference documentation is interpreted content for use in open source projects. Check against [official documentation sources](https://developer.android.com/google/play) when dealing with defects or issues that may come up from interpreting this skill's references.

Licensed under **Apache-2.0**; see [LICENSE](LICENSE). Part of the [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library.
