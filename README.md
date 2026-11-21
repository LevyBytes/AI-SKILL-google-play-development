# Google Play Development Agent Skill

![Google Play Development agent skill: Release + Signing, Billing + Integrity, Screenshots + APIs](.github/readme-banner.png)

Gives Claude Code, Codex and other coding agents a Google Play reference for Android apps: app signing and App Bundles, Play Billing and subscriptions, Play Integrity, asset and feature delivery, in-app reviews and updates, the Engage SDK and the Developer APIs. It also includes a store listing screenshot checker that audits phone, tablet, desktop and Android XR sets against saved Play Console limits.

## Install

```sh
npx skills add LevyBytes/AI-SKILL-google-play-development -g
```

This installs the skill as `google-play-development` for each coding agent it finds on your computer; without `-g` it goes into the current project only. The command needs Node.js 22.20 or later.

<details>
<summary>Install without Node.js</summary>

Clone the repository into your agent's skills folder:

| Agent | Command |
| --- | --- |
| Claude Code | `git clone https://github.com/LevyBytes/AI-SKILL-google-play-development ~/.claude/skills/google-play-development` |
| Codex | `git clone https://github.com/LevyBytes/AI-SKILL-google-play-development ~/.agents/skills/google-play-development` |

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
