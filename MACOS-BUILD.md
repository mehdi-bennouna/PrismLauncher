# Building on macOS

This builds the launcher and creates `PrismLauncher.dmg` with the same steps
Prism Launcher's own CI uses (`.github/workflows/build.yml` and
`.github/actions/package/macos`): Qt from the Qt installer, the other libraries
through vcpkg, a universal Intel + Apple Silicon binary, then sign and package.

There are two ways to run those steps: on GitHub Actions, or on your own Mac.

## On GitHub Actions

The workflows are the unmodified upstream ones, so this is exactly upstream's
build.

1. Enable workflows once in the fork's **Actions** tab.
2. Open **Actions → Build → Run workflow**, choose the branch and set the build
   type to `Release`.
3. When the macOS job finishes, download the artifact named
   `PrismLauncher-macOS-<commit>-Release.dmg` from the run page.

The `Build` workflow does not run on a plain push. Pushing a tag runs it for
every platform and creates a draft release with the `.dmg` attached.

## On your own Mac

All commands are run from the repository root.

### 1. Install the tools (once)

You need the Xcode command line tools (`xcode-select --install`) and Homebrew.

```sh
brew install cmake ninja pkgconf python openjdk@17
```

`openjdk@17` compiles the launcher's small Java helper jars. They target
Java 7, which newer JDKs can no longer compile for.

### 2. Install Qt (once)

CI uses Qt 6.11.2 with the `qtimageformats` and `qtnetworkauth` modules. Install
the same build into `~/Qt`:

```sh
python3 -m venv ~/Qt/aqt-venv
~/Qt/aqt-venv/bin/pip install aqtinstall
~/Qt/aqt-venv/bin/aqt install-qt mac desktop 6.11.2 clang_64 \
  -m qtimageformats qtnetworkauth -O ~/Qt
```

This downloads about 1.4 GB. If upstream moves to a newer Qt, the version is
the `qt-version` of the macOS entry in `.github/workflows/build.yml`.

### 3. Fetch the submodules (once)

```sh
git submodule update --init --depth 1
```

### 4. Configure, build and test

If `build/` or `install/` hold a build made another way, remove them first
(`rm -rf build install`).

```sh
export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
export Qt6_DIR=~/Qt/6.11.2/macos
export PATH="$Qt6_DIR/bin:$PATH"

export ARTIFACT_NAME=macOS-Qt6
export BUILD_PLATFORM=no-ms            # upstream's CI uses "official"
export CMAKE_OSX_ARCHITECTURES="x86_64;arm64"
export MACOSX_DEPLOYMENT_TARGET=13.0

cmake --preset ci -D VCPKG_HOST_TRIPLET=universal-osx -D VCPKG_TARGET_TRIPLET=universal-osx
cmake --build --preset ci --config Release
ctest --preset ci --build-config Release
```

The first configure takes a few minutes because vcpkg downloads and builds the
libraries. Later runs reuse them.

Two configure warnings are expected and harmless:

- `Xcode 0.0 is too old ... Not compiling liquid glass icons` appears when only
  the command line tools are installed, not full Xcode.
- `Unable to find clang-format` only affects a formatting helper target.

### 5. Sign and create the DMG

```sh
cmake --install build --config Release

cd install
chmod +x "PrismLauncher.app/Contents/MacOS/prismlauncher"
codesign --sign - --deep --force \
  --entitlements ../program_info/AdhocSignedApp.entitlements \
  --options runtime "PrismLauncher.app/Contents/MacOS/prismlauncher"
mv "PrismLauncher.app" "Prism Launcher.app"

ditto -c -k --sequesterRsrc --keepParent "Prism Launcher.app" ../PrismLauncher.zip

mkdir -p src
cp -R "Prism Launcher.app" src/
ln -s /Applications src/
hdiutil create \
  -volname "Prism Launcher $(git rev-parse --short HEAD)" \
  -srcfolder src -ov -format ULMO ../PrismLauncher.dmg
cd ..
```

The result is `PrismLauncher.dmg` (and `PrismLauncher.zip`) in the repository
root.

The install step prints `Codesign signing error` and
`codesign verification error` lines that end in
`code object is not signed at all`. That is expected: bundling Qt into the app
invalidates the signatures, and the `codesign` command after it signs the
finished bundle. `hdiutil` also prints a deprecation warning, which can be
ignored.

### 6. Check the result

```sh
codesign --verify --deep --strict "install/Prism Launcher.app"   # prints nothing on success
lipo -archs "install/Prism Launcher.app/Contents/MacOS/prismlauncher"   # x86_64 arm64
find "install/Prism Launcher.app" -type f -exec otool -L {} + 2>/dev/null | grep -c /opt/homebrew   # 0
```

The last line counts references to Homebrew libraries. It must be `0` for the
app to run on a Mac that does not have Homebrew.

## Installing

Open `PrismLauncher.dmg` and drag **Prism Launcher** onto **Applications**. Quit
the launcher first if it is running.

Your instances, accounts and settings live in
`~/Library/Application Support/PrismLauncher`, not in the app, so replacing the
app does not touch them.

## How this differs from an official release

- The app is ad-hoc signed and not notarised, because that needs upstream's
  Apple Developer certificate. A `.dmg` downloaded from GitHub or copied to
  another Mac is blocked on first launch until you allow it under
  System Settings → Privacy & Security.
- Without full Xcode 26 the liquid glass icons are skipped and the regular icon
  is used.
- The updater is disabled, so the app never offers to replace itself with an
  official release. To update, build a newer version.
- The About dialog shows the platform as `no-ms` instead of `official`.

## Updating to a newer release

```sh
git fetch origin
git switch feature/offline-accounts
git rebase origin/release-12.x   # or the newest release-N.x branch
git submodule update --init --depth 1
```

Then merge the feature branch into the default branch again and repeat steps 4
and 5. If the build fails after a large upstream change, delete `build/` and
`install/` and start again from step 4.

## Quicker alternative: Homebrew libraries

For a build you only run on this Mac, Homebrew's Qt and libraries avoid the Qt
download and the vcpkg step. The result is Apple Silicon only and uses whatever
Qt version Homebrew ships, so it is not the same as upstream's build.

It is also not self-contained. The bundled Qt frameworks load about 20
libraries from `/opt/homebrew` at launch, so the app only starts on a Mac that
has those Homebrew packages installed, and it stops working if they are
removed. The Homebrew check in step 6 does not print `0` for this build.

```sh
brew install cmake ninja pkgconf extra-cmake-modules \
  qtbase qtsvg qttools qtnetworkauth \
  cmark tomlplusplus libarchive qrencode \
  openjdk@17

git submodule update --init libraries/libnbtplusplus

export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DCMAKE_INSTALL_PREFIX=install \
  -DCMAKE_PREFIX_PATH="/opt/homebrew;/opt/homebrew/opt/libarchive" \
  -DJAVA_HOME="$JAVA_HOME" \
  -DLauncher_ENABLE_JAVA_DOWNLOADER=ON
cmake --build build
cmake --install build
```

Then sign and package `install/PrismLauncher.app` as in step 5, skipping its
first line.
