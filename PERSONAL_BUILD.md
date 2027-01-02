# Personal Build Guide (`personal-build` branch)

Instructions for human developers and AI agents building a side-by-side personal APK from the `personal-build` branch on `KMohZaid/entinygram-android`.

## Rules for AI Agents

- **Never modify `main`**, `src/`, `patches/`, or `tools/entiny/` for personal build config.
- **Never edit `AGENTS.md`, `CLAUDE.md`, or `.gitignore`** for personal build notes.
- **Never commit secrets, keystores, passwords, bot tokens, or `google-services.json`**. Always store them in GitHub Actions secrets via `gh secret set`.
- **Never print secret values** in logs or chat output.
- **Never open PRs or push to `entinyGram/android`**. All `gh` commands for personal builds target `--repo KMohZaid/entinygram-android`.
- **Push workflow changes over SSH** (`git@github.com:KMohZaid/entinygram-android.git`) if the HTTPS `gh` token lacks `workflow` scope.

## Branch Strategy

- `main` stays synced with upstream `entinyGram/android` for clean contributions/PRs.
- `personal-build` carries only:
  - `.github/workflows/apk.yml` (personal build overrides)
  - `personal-assets/chika_icon_adaptive.png` (custom Chibi Chika + entinyGram launcher icon)
  - `PERSONAL_BUILD.md` (this file)
- On CI runners, `apk.yml` patches `worktree/` and `src/fork/helpers/security/SystemAccountHelper.kt` ephemerally after `cargo entiny setup --ci`:
  - `applicationId` → `vars.APP_PACKAGE_ID`
  - Android `accountType` (`ContactsController.java`, `auth.xml`, `sync_contacts.xml`, `SystemAccountHelper.kt`) → `vars.APP_PACKAGE_ID`
  - `AppName` / `AppNameBeta` across `values*/strings.xml` → `vars.APP_DISPLAY_NAME`
  - Launcher icon → `personal-assets/chika_icon_adaptive.png` (replaces `icon_foreground_inu` and `icon_foreground_inu_round`)
  - APK filenames in `out/version.json` → `vars.APK_NAME_PREFIX` prefix (keeping `-beta`/`-arm64-<base>-<versionCode>.apk` and `armeabi-v7a`)
  - Signing alias → `secrets.KEY_ALIAS` (fallback `mrtv`)
- Default builds produce **both `arm64-v8a` and `armeabi-v7a`**.
- GitHub Releases and website changelog sync are **disabled**. Builds publish only:
  - 30-day signed APK GitHub Actions artifact
  - Rich Telegram message (`RICH_POST=1`) via `cargo entiny release-send out --ci-only` (MTProto, exact `@entinyGramCI` rich format with both APKs embedded and expandable `what's new`)

## Required GitHub Secrets

| Secret | Scope | Purpose |
| --- | --- | --- |
| `GOOGLE_SERVICES_JSON` | Repo | Firebase config whose `package_name` matches `vars.APP_PACKAGE_ID` |
| `KEYSTORE_BASE64` | Environment `signing` | Base64-encoded PKCS12 release keystore |
| `KEYSTORE_PASSWORD` | Environment `signing` | Keystore password |
| `KEY_PASSWORD` | Environment `signing` | Key password |
| `KEY_ALIAS` | Environment `signing` | Key alias inside the keystore (e.g. `chika`) |
| `TELEGRAM_API_ID` | Repo | Telegram MTProto API ID for `release-send` |
| `TELEGRAM_API_HASH` | Repo | Telegram MTProto API hash for `release-send` |
| `TELEGRAM_BOT_TOKEN` | Repo | Bot token used by `release-send` to send APKs |

## GitHub Variables & Optional Publishing Controls

| Name | Type | Current / Default | Upstream `entinyGram/android` Purpose |
| --- | --- | --- | --- |
| `APP_PACKAGE_ID` | Var | `dev.kmohzaid.entinygram.chika` | Personal only — enables side-by-side install |
| `APP_DISPLAY_NAME` | Var | `Chika entinyGram` | Personal only — launcher & app label |
| `APK_NAME_PREFIX` | Var | `entinygram-chika` | Personal only — output APK filename prefix |
| `TELEGRAM_CI_CHANNEL` | Var | Personal chat username | Target username for `--ci-only` Telegram upload |
| `TELEGRAM_CHANNEL` | Var | Personal chat username | Fallback target username |
| `INU_VARS_TOKEN` | Secret | Unset (optional) | PAT with `variables: write` to auto-bump counters below (`continue-on-error: true`) |
| `INU_DAY_STATE` | Var | Unset → `0` | `YYYYMMDD:N` daily `versionCode` slot (0–9); without `INU_VARS_TOKEN`, stays at slot `0` per UTC day |
| `INU_TRACK_STATE` | Var | Unset → `0` | `<base> beta:N release:N` track counters for post labels |
| `LAST_BUILD_SHA` | Var | Unset | Base commit for beta diff list & compare link (empty falls back to last 30 commits) |
| `LAST_RELEASE_SHA` | Var | Unset | Base commit for stable diff list |
| `MTPROTO_SESSION` | Secret | Unset (optional) | Cached MTProto bot session; bot logs in fresh when unset |
| `GH_VARS_TOKEN` | Secret | Unset (optional) | PAT with `secrets: write` to persist refreshed `MTPROTO_SESSION` |
| `CHANGELOG_TOKEN` | Secret | Unused | Only used by `release-site` (disabled on `personal-build`) |
| `release_cover_url` | Dispatch input | Empty | Public HTTPS cover image URL (only affects main-channel posts; unused with `--ci-only`) |

## Common Commands

```bash
# Trigger beta-format build (RICH_POST=0: APK with entinyGram beta caption)
gh workflow run apk.yml --repo KMohZaid/entinygram-android --ref personal-build -f prerelease=true

# Trigger rich-post format build (RICH_POST=1: embedded APK + expandable notes, no GitHub release)
gh workflow run apk.yml --repo KMohZaid/entinygram-android --ref personal-build -f prerelease=false

# Also build armeabi-v7a (32-bit)
gh workflow run apk.yml --repo KMohZaid/entinygram-android --ref personal-build -f prerelease=true -f build_arm7=true

# List and watch runs
gh run list --repo KMohZaid/entinygram-android --branch personal-build --limit 5
gh run watch <run-id> --repo KMohZaid/entinygram-android
```

## Updating `personal-build` from Upstream `main`

```bash
git checkout main
git pull upstream main   # or sync fork on GitHub first and pull origin main
git checkout personal-build
git rebase main
git push --force-with-lease git@github.com:KMohZaid/entinygram-android.git personal-build
```

## Rotating Secrets

```bash
# Example: update signing keystore in the signing environment
base64 -w 0 /path/to/keystore.p12 | gh secret set KEYSTORE_BASE64 --repo KMohZaid/entinygram-android --env signing
gh secret set KEYSTORE_PASSWORD --repo KMohZaid/entinygram-android --env signing
gh secret set KEY_PASSWORD --repo KMohZaid/entinygram-android --env signing
gh secret set KEY_ALIAS --repo KMohZaid/entinygram-android --env signing

# Example: update google-services.json
gh secret set GOOGLE_SERVICES_JSON --repo KMohZaid/entinygram-android < /path/to/google-services.json
```
