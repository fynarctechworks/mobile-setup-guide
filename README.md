# Mobile app build and ship setup (Claude Code)

This lists what is installed on our build Mac (checked 30 December 2026) and how to set up the same on another Mac or a Windows PC. The skills are in `claude-skills-bundle.zip` in this repository.

## 1. What Windows can and cannot do

| Task | macOS | Windows |
|---|---|---|
| Android: build, emulator, Play upload | Yes | Yes |
| iOS: Expo apps | Local or EAS cloud | EAS cloud only (`eas build`, not `--local`) |
| iOS: Flutter apps | Yes | No. Needs a Mac or cloud macOS CI |
| iOS: native SwiftUI apps | Yes | No. Needs a Mac |
| iOS Simulator | Yes | No |

## 2. What our apps are built with

| Stack | Apps | Release route |
|---|---|---|
| Expo / React Native | QOrder, MuscleX, StimuliIQ, SmartVidya, Irumudi | `eas build` or `expo prebuild` + Xcode/Gradle; `asc` for App Store; Fastlane or Play Console for Android |
| Flutter | KIKI (FYN-CORE), RummyScore | `flutter build appbundle` / `ipa`; `asc` for upload |
| Native Swift + Kotlin | Kavach | Xcode (XcodeGen on this Mac) and Gradle |

Each project pins its own SDK versions. Read its `CLAUDE.md` and release notes before building.

## 3. Versions on the build Mac

- macOS 27.0.1 (Apple Silicon), 16 GB RAM
- Xcode 27.3, iOS 27.0 simulator runtime
- Node 24.18, npm 11.16, pnpm 11.9
- Flutter 3.47.5 (stable), Dart 3.13.4
- Java: Android Studio's bundled JDK 25 (`JAVA_HOME`), plus OpenJDK 17 (used for MuscleX Android and Maestro)
- Android: build-tools 35, 36, 37; platforms 34, 36, 37; NDK 27.0.12077973 and 27.1.12297006; CMake 3.22.1; emulator 37.1; system image `android-36;google_apis;arm64-v8a`
- CocoaPods 1.17, Ruby 4.0.6, Python 3.14, uv 0.12
- Git 2.55, GitHub CLI 2.95, Docker 29.9
- Claude Code 2.1.311

## 4. Command line tools

| Tool | Used for |
|---|---|
| `claude` | Claude Code |
| `git`, `gh` | Source control, pull requests |
| `node`, `npm`, `pnpm` | JavaScript and Expo apps |
| `eas` (run as `npx --yes eas-cli@latest`) | Expo cloud builds. Plain `npx eas` is a different, broken package |
| `flutter`, `dart` | Flutter apps |
| `adb`, `sdkmanager`, `emulator` | Android |
| `xcodebuild`, `xcrun`, `pod`, `xcodegen` | iOS (Mac only) |
| `asc` | App Store Connect: upload, TestFlight, metadata, review submission |
| `fastlane` | Play Store upload. Installed per project with `bundle install`, not globally |
| `maestro` | UI tests on simulator and emulator |
| `supabase`, `docker` | Backend and local database |
| `aws`, `cloudflared` | Hosting and tunnels |
| `gitleaks`, `trufflehog`, `semgrep`, `osv-scanner` | Secret and security scans before release |
| `rtk` | Shortens command output so Claude uses fewer tokens |
| `graphify` | Builds a map of a large codebase |
| `ffmpeg`, `cwebp`, `potrace`, `poppler`, `whisper.cpp` | Images, video, PDF, transcripts |
| `deno`, `cliclick` | Scripting and Mac automation |

## 5. Install on a Mac

Install Xcode from the App Store first, open it once, then:

```bash
sudo xcodebuild -license accept
```

Install [Homebrew](https://brew.sh), then:

```bash
brew install node git gh cocoapods ruby xcodegen uv asc rtk ffmpeg openjdk@17 gitleaks trufflehog semgrep osv-scanner cloudflared awscli
```

```bash
brew install --cask android-studio flutter visual-studio-code
```

```bash
brew install supabase/tap/supabase mobile-dev-inc/tap/maestro
```

```bash
npm install -g pnpm
```

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Also install Docker Desktop and the Claude desktop app.

Open Android Studio, use SDK Manager to install "Command-line Tools (latest)", then add to `~/.zshrc`:

```bash
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
export ANDROID_HOME="$HOME/Library/Android/sdk"
export PATH="$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator:$PATH"
```

In a new terminal:

```bash
sdkmanager "platform-tools" "emulator" "platforms;android-36" "platforms;android-37.0" "build-tools;36.0.0" "build-tools;37.0.0" "ndk;27.1.12297006" "cmake;3.22.1" "system-images;android-36;google_apis;arm64-v8a"
```

```bash
flutter doctor --android-licenses
```

```bash
flutter doctor
```

Do not also install `android-platform-tools` or `android-commandlinetools` from Homebrew. Our Mac has them and ends up with three `adb` copies, which confuses device detection.

## 6. Install on Windows (PowerShell)

```powershell
winget install Anthropic.ClaudeCode
winget install Git.Git
winget install GitHub.cli
winget install OpenJS.NodeJS.LTS
winget install Google.AndroidStudio
winget install EclipseAdoptium.Temurin.17.JDK
winget install astral-sh.uv
winget install rtk-ai.rtk
winget install --id Rorkai.ASC --exact
```

If `winget` cannot find `asc`, download it from the [releases page](https://github.com/rorkai/App-Store-Connect-CLI/releases).

Then:

```powershell
npm install -g pnpm
```

```powershell
setx ANDROID_HOME "$env:LOCALAPPDATA\Android\Sdk"
```

Add `%LOCALAPPDATA%\Android\Sdk\platform-tools`, `...\emulator` and `...\cmdline-tools\latest\bin` to `Path`. Run the `sdkmanager` command from section 5, changing `arm64-v8a` to `x86_64` on an Intel or AMD PC.

- Flutter: follow [docs.flutter.dev/install](https://docs.flutter.dev/install).
- Maestro: follow [docs.maestro.dev](https://docs.maestro.dev). We have not checked its Windows CLI install.
- Supabase: use `npx supabase`.
- If a shell script in a project fails in PowerShell, run it in Git Bash or WSL.

## 7. Claude Code skills, plugins and servers

### 7a. Skills in the zip

| Skill | What it does |
|---|---|
| `ui-ux-pro-max` | UI/UX styles, colours, fonts, guidelines ([source](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)) |
| `saved-design` | Our saved UI references, including premium-feel motion and app polish |
| `saved-security` | Launch and security checklist |
| `saved-development` | Saved developer tools |
| `instagram-download` | Downloads Instagram posts. Optional, not needed for apps |

The zip has two folders: `skills/` and `Instagram/` (the notes the `saved-*` skills refer to).

Mac, run from a clone of this repository:

```bash
mkdir -p ~/.claude/skills && unzip claude-skills-bundle.zip -d /tmp/cs && cp -R /tmp/cs/skills/. ~/.claude/skills/ && cp -R /tmp/cs/Instagram ~/
```

Windows:

```powershell
Expand-Archive claude-skills-bundle.zip $env:TEMP\cs; New-Item -ItemType Directory -Force $HOME\.claude\skills; Copy-Item $env:TEMP\cs\skills\* $HOME\.claude\skills -Recurse -Force; Copy-Item $env:TEMP\cs\Instagram $HOME -Recurse -Force
```

### 7b. Skills and plugins to install

Run these inside Claude Code.

Unslop (fixes AI-looking UI):

```text
/plugin marketplace add heydamir/unslop
/plugin install unslop@heydamir
```

App Store Connect skills:

```text
/plugin marketplace add rorkai/app-store-connect-cli-skills
/plugin install asc@rorkai
```

Our Mac has these skills in `~/.agents/skills` (from `asc install-skills`), which Claude Code does not load. Use the plugin above instead.

Graphify and RTK, in a terminal:

```bash
uv tool install graphifyy
```

```bash
graphify install
```

```bash
rtk init -g
```

`rtk` adds a hook that rewrites shell commands. Remove it with `rtk init -g --uninstall`. Its hook behaviour on native Windows is not verified.

### 7c. Comes with a Claude account

Sign in with his own Claude account. Then:

- Built in: Word, PDF, PowerPoint, Excel, document, research and browser skills.
- Built into the desktop app: the in-app browser, computer use, and on Mac the iOS Simulator panel.
- Connect in claude.ai settings: **Figma** (brings the Figma skills), and Gmail if wanted.
- Install the **Claude in Chrome** extension for work in store consoles.

### 7d. MCP servers

Add inside a project folder. Most of our repos already list theirs in `.mcp.json`.

```bash
claude mcp add --transport http supabase https://mcp.supabase.com/mcp
```

```bash
claude mcp add shadcn -- npx -y shadcn@latest mcp
```

```bash
claude mcp add playwright -- npx -y @playwright/mcp@latest
```

### 7e. Project agents and skills

Some repos have their own agents in `.claude/agents/` (release manager, store compliance reviewer, iOS and Android developers, security reviewer, QA). MuscleX, Kavach and StimuliIQ commit them, so they arrive with the clone. QOrder's agents and skills are not committed; ask for its `.claude` folder.

### 7f. Optional: our cost rules

Paste into `~/.claude/CLAUDE.md`:

```markdown
- Do small, well-specified work in the main session. Run at most two or three subagents at once.
- Use a cheaper model for narrow subagent tasks.
- Give subagents exact files, the problem and the acceptance test.
- Keep context short: use /compact on long tasks and /clear for unrelated work.
```

## 8. Accounts and access

He gets his own login for each. Do not share passwords.

| Service | What to give him |
|---|---|
| GitHub | He already has access to `fynarctechworks`. See below for the other repos |
| Apple (App Store Connect, team FYNARCTECHWORKS) | Invite as a user (Developer or App Manager). He needs an App Store Connect API key for `asc` |
| Google Play Console | Invite his Google account with release permission for the apps he ships |
| Expo | Add him to the `@fynarc` organisation. Some older apps are on other Expo accounts |
| Supabase, Vercel, Firebase | Invite to the projects he works on |

### Repositories

| App | Where | Access |
|---|---|---|
| MuscleX | `fynarctechworks/musclex` | Has it |
| RummyScore | `fynarctechworks/RummyScore` | Has it |
| Kavach | `fynarctechworks/kavach-app` | Has it |
| Irumudi | `fynarctechworks/irumudi` | Has it |
| QOrder | `FYN-ARC-TECHWORKS-PVT-LTD/QOrder` | Separate organisation: invite him |
| StimuliIQ | `stimuliIQ/stimuliIQ-app` | Separate organisation: invite him |
| KIKI (FYN-CORE) | No GitHub remote | Push it to GitHub first |
| SmartVidya apps | Not in git on this Mac | Share the source another way |

After `gh auth login`, clone with:

```bash
gh repo clone fynarctechworks/musclex
```

Sign in to the tools:

```bash
gh auth login
```

```bash
npx --yes eas-cli@latest login
```

```bash
asc auth login --name fynarc --key-id KEY_ID --issuer-id ISSUER_ID --private-key /path/to/AuthKey.p8 --network
```

```bash
asc auth status --validate
```

## 9. Signing files and secrets

These are not in this guide or the zip, on purpose.

- **Android upload keys** (`.jks`, `key.properties`): each update to an existing app must be signed with the same key. Share only for apps he will release, through a password manager, never chat or git.
- **iOS certificates:** let Xcode or EAS create his own, or export one securely if needed.
- **`.env` files and service account JSON:** share per project through a password manager.
- **App Store `.p8` keys:** he should have his own.

## 10. How we ship

**Expo, iOS:** raise the version or build number, then `npx --yes eas-cli@latest build --platform ios --profile production` (or `npx expo prebuild` and archive with Xcode). Upload with `asc builds upload --app APP_ID --ipa app.ipa`.

**Flutter:** raise `version` in `pubspec.yaml`, then `flutter build appbundle --release` or `flutter build ipa --release`.

**Android:** build a signed `.aab`, upload through Fastlane (where the project has it) or Play Console. Every upload needs a higher `versionCode`.

**Rules that have saved us:**

1. Check the release build points at the production API, not `localhost`.
2. After an iOS upload, wait until App Store Connect shows the build as valid. "Upload succeeded" can still fail in processing.
3. Deploy the matching backend before submitting an app that depends on it.
4. Test on both Android and iOS before calling it done.
5. Check free disk space before a native build.
6. Submitting for review or releasing to production needs a clear go-ahead.

## 11. Check the setup

```bash
claude --version
```

```bash
flutter doctor
```

```bash
adb devices
```

```bash
asc auth doctor
```

Then start Claude Code in a project and type `/` to see the installed skills.
