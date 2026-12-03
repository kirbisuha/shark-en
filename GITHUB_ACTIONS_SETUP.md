# GitHub Actions Setup for Shark-en

## Quick Start

### 1. Create a GitHub Repository
```bash
# On your local machine
cd Shark-en
git init
git add .
git commit -m "Initial commit with 6.6.89 profile fix"
gh repo create shark-en --private --source=. --push
# OR manually create at https://github.com/new and push
```

### 2. Enable GitHub Actions
Go to your repo → **Actions** tab → Enable workflows

### 3. For Signed Release APKs (Optional)
Add these secrets in **Settings → Secrets and variables → Actions**:

| Secret Name | Value |
|-------------|-------|
| `KEYSTORE_BASE64` | Base64 encoded keystore file (`base64 -w0 keystore.jks`) |
| `KEYSTORE_PASSWORD` | Keystore password |
| `KEY_ALIAS` | Key alias |
| `KEY_PASSWORD` | Key password |

Then uncomment the signing section in `.github/workflows/build.yml`.

### 4. Trigger a Build
- **Automatic**: Push to `main`/`master` or create a tag `v*`
- **Manual**: Go to Actions → Build Shark-en → Run workflow

### 5. Download Artifacts
- **Debug APK**: Actions → Build Shark-en → artifacts → `shark-en-debug-apk`
- **Release APK**: Actions → Build Shark-en → artifacts → `shark-en-release-apk`
- **Releases**: Tags → Assets (auto-created on tag push)

## Workflow Details

### Jobs
1. **build-native**: Compiles all Rust/C native libraries (`libk66118.so`, `libk61269.so`, etc.)
2. **build-apk**: Builds Debug + Release APKs using Gradle
3. **release**: Creates GitHub Release with APKs (on version tags)

### Caching
- Cargo cache (Rust dependencies)
- Gradle cache (Android dependencies)
- Speeds up subsequent builds significantly

### Requirements Met
- ✅ Android NDK r28c
- ✅ Rust stable + aarch64-linux-android target
- ✅ JDK 21 (Temurin)
- ✅ Android SDK API 34
- ✅ Submodules support

## Local Testing Before Push
```bash
# Test the native build locally (if you have NDK/Rust)
cd exploit/rust-kplant
for f in k66118 k61269 k61238 k61258 v2502; do
  cargo build --release --target aarch64-linux-android --no-default-features --features $f
done
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `Cargo.toml` feature missing | Check feature names match Cargo.toml |
| NDK not found | Uses `android-actions/setup-android` automatically |
| Gradle wrapper missing | `chmod +x gradlew` is in workflow |
| Signing failed | Verify base64 keystore and passwords |

## Notes
- The workflow builds **all kernel variants** (k66118, k61269, etc.) not just your 6.6.89 fix
- Native libs are uploaded as artifacts between jobs
- Release job only runs on version tags (`v1.0.0`, `v2.5.7`, etc.)