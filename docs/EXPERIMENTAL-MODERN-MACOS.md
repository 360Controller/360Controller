# Experimental wireless Xbox 360 support on modern macOS

## Status and scope

This document records experimental development work on the
wireless Xbox 360 controller driver under macOS Sequoia.

It does not establish official support for modern macOS releases.

The experiments cover only the following kernel extensions:

- WirelessGamingReceiver.kext
- Wireless360Controller.kext

The complete installer, preference pane, wired controllers and
other Xbox controller families have not been validated.

Kernel extensions execute privileged code. Experimental builds
may cause kernel panics, boot failures or data loss.

Maintain a verified backup and a recovery environment before
attempting runtime testing.

## 1. Reference environment

| Component | Configuration |
| --- | --- |
| Computer | iMac12,2, Mid 2011 |
| CPU | Intel Core i7-2600 |
| Architecture | x86_64 |
| GPU | AMD Radeon HD 6970M |
| Operating system | macOS Sequoia 15.8.4 |
| OS build | 24H326 |
| Boot environment | OpenCore Legacy Patcher |
| Receiver | Official Microsoft wireless receiver |
| USB vendor ID | 045e |
| USB product ID | 0719 |
| Build tools | Xcode 16.4 (16F6) |
| Modern SDK | macOS 15.5 |
| Legacy headers | macOS 10.13 SDK, Xcode 9.4.1 |

The original runtime experiments were performed using an
Alpha3-derived implementation.

The proposed upstream changes target the modern-rewrite branch,
at the Alpha6 release (e201ad5).

These are distinct source baselines.

## 2. Source checkout

    git clone https://github.com/360Controller/360Controller.git
    cd 360Controller
    git switch --detach v1.0.0-alpha.6

The commands below describe the build environment used for
the experimental patches.

Building unmodified Alpha6 does not establish compatibility
with macOS Sequoia.

## 3. Build prerequisites

Install the full Xcode 16.4 application.

    sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
    sudo xcodebuild -runFirstLaunch

Verify the selected toolchain:

    xcodebuild -version
    xcodebuild -showsdks

The modern SDK does not provide all the legacy kernel headers
required by these driver targets.

Obtain Xcode 9.4.1 through Apple's developer downloads,
subject to Apple's applicable licensing terms.

https://developer.apple.com/download/all/

Extract the legacy macOS SDK from that Xcode installation.

The legacy Xcode application does not need to be executed.

Do not redistribute Apple's SDK or kernel headers as part
of this project.

## 4. Configure the build environment

Adjust SDK to point to the local macOS 10.13 SDK.

    SDK="/path/to/MacOSX10.13.sdk"
    KH="$SDK/System/Library/Frameworks/Kernel.framework"
    BUILD="$HOME/build-360Controller-modern"

Verify the required legacy header:

    test -f "$KH/Headers/IOKit/usb/IOUSBHostInterface.h"

Create a local configuration file if one does not exist:

    test -f DeveloperSettings.xcconfig || touch DeveloperSettings.xcconfig

Do not commit signing credentials or local SDK paths.

## 5. Compile the wireless kernel extensions

Run the following commands from the repository root:

    for TARGET in WirelessGamingReceiver Wireless360Controller
    do
        xcodebuild \
            -project "360 Driver.xcodeproj" \
            -scheme "$TARGET" \
            -configuration Release \
            -sdk macosx15.5 \
            -destination 'platform=macOS,arch=x86_64' \
            -derivedDataPath "$BUILD/DerivedData-$TARGET" \
            ARCHS=x86_64 \
            MACOSX_DEPLOYMENT_TARGET=10.13 \
            "KERNEL_EXTENSION_HEADER_SEARCH_PATHS=\"$KH/Headers\" \"$KH/PrivateHeaders\"" \
            CONFIGURATION_BUILD_DIR="$BUILD/Products" \
            CODE_SIGNING_REQUIRED=NO \
            CODE_SIGNING_ALLOWED=NO \
            CODE_SIGN_IDENTITY="" \
            GCC_TREAT_WARNINGS_AS_ERRORS=NO \
            build > "$BUILD-$TARGET.log" 2>&1 || break
    done

Inspect both build logs and confirm BUILD SUCCEEDED.

Expected products:

    $BUILD/Products/WirelessGamingReceiver.kext
    $BUILD/Products/Wireless360Controller.kext

These commands produce unsigned experimental binaries.

They do not change the operating system's security settings.

Linker warnings concerning libkmodc++ built for macOS 15.5
while targeting macOS 10.13 were observed.

The deployment target alone does not establish backward
compatibility with High Sierra.

## 6. Static validation

For each compiled extension:

    for TARGET in WirelessGamingReceiver Wireless360Controller
    do
        KEXT="$BUILD/Products/$TARGET.kext"
        BIN="$KEXT/Contents/MacOS/$TARGET"

        file "$BIN"
        dwarfdump --uuid "$BIN"
        shasum -a 256 "$BIN"
        plutil -lint "$KEXT/Contents/Info.plist"

        sudo kmutil libraries -p "$KEXT" \
            > "$BUILD-$TARGET-kmutil.log" 2>&1

        echo "$TARGET: kmutil exit code $?"
    done

The expected architecture is x86_64.

Inspect dependency resolution logs, including the receiver
dependency of Wireless360Controller.

Dependency resolution may depend on the receiver already
present in the system's kernel collections.

Successful symbol resolution does not establish ABI
compatibility, runtime correctness or memory safety.

## 7. Experimental runtime testing

Use a dedicated test installation where possible.

Before loading any kernel extension, record the existing
security configuration without changing it:

    csrutil status
    csrutil authenticated-root status
    nvram boot-args
    sudo kmutil showloaded

The reference OCLP installation already had a customized
security configuration.

No additional global AMFI or SIP changes were made for
the successful legacy-driver experiments.

Do not assume that unsigned kernel extensions can be loaded
on a standard macOS installation.

Do not disable security protections merely to reproduce
these experiments.

Stage the two experimental extensions:

    STAGE="$HOME/Xbox360-Test"

    mkdir -p "$STAGE"

    sudo ditto \
        "$BUILD/Products/WirelessGamingReceiver.kext" \
        "$STAGE/WirelessGamingReceiver.kext"

    sudo ditto \
        "$BUILD/Products/Wireless360Controller.kext" \
        "$STAGE/Wireless360Controller.kext"

    sudo chown -R root:wheel \
        "$STAGE/WirelessGamingReceiver.kext" \
        "$STAGE/Wireless360Controller.kext"

    sudo chmod -R go-w \
        "$STAGE/WirelessGamingReceiver.kext" \
        "$STAGE/Wireless360Controller.kext"

On an appropriately configured experimental system:

    sudo kmutil load --verbose \
        -p "$STAGE/WirelessGamingReceiver.kext" \
        -p "$STAGE/Wireless360Controller.kext"

The reference installation initially returned error code 27,
indicating that approval was required.

Approval through System Settings, Privacy & Security,
followed by a reboot and another load attempt, was successful
on that installation.

Approval requirements may differ on other systems.

Do not bypass a failed security approval.

## 8. Runtime diagnostics

Verify the loaded extensions:

    sudo kmutil showloaded | grep -iE \
        'WirelessGamingReceiver|Wireless360Controller'

Inspect USB and HID enumeration:

    system_profiler SPUSBDataType
    ioreg -r -c WirelessGamingReceiver -l
    ioreg -r -c Wireless360Controller -l
    hidutil list

Inspect kernel messages:

    sudo dmesg | grep -iE \
        'WirelessGamingReceiver|QueueRead|WGR-v3'

A successfully loaded extension does not necessarily mean
that the USB receiver or controller has initialized.

Check the complete input path:

1. Receiver USB enumeration.
2. Receiver initialization and asynchronous reads.
3. Wireless controller connection.
4. HID device enumeration.
5. Button, axis and trigger input.
6. Application recognition.
7. Shutdown and reconnection behavior.

## 9. Experimental findings

### USB host buffers

See pull request #1302:

https://github.com/360Controller/360Controller/pull/1302

The initial Alpha3-derived receiver failed to start
asynchronous USB reads with error 0xe00002c2.

Using IOUSBHostInterface::createIOBuffer with explicit
transfer directions allowed four receiver interfaces to
initialize successfully.

The allocator and direction changes were tested together.

The Alpha6 port passed compilation and static checks.
Its exact runtime behavior remains unverified.

### Receiver lifecycle

See pull request #1303:

https://github.com/360Controller/360Controller/pull/1303

A receiver disconnection was followed by a shutdown hang
and an IOHIDFamily kernel panic.

The experimental changes introduce shutdown admission
guards and additional buffer error handling.

A preliminary restart with the receiver connected succeeded
using the Alpha3-derived implementation.

The atomic shutdown flag does not drain in-flight callbacks
or establish complete synchronization.

The original panic's cause has not been conclusively
established. Repeated disconnection testing remains pending.

### Modern HID compatibility

See pull request #1304:

https://github.com/360Controller/360Controller/pull/1304

An experimental Alpha3-derived DualSense-compatible HID
profile was successfully recognized by:

- Chrome gamepad testing
- Amazon Luna
- Roblox
- macOS Game Controllers settings

The upstream proposal preserves the original Xbox 360
profile by default and introduces an optional experimental
compatibility profile.

The Alpha6 proposal passed compilation and static checks.

Runtime selection and operation of both profiles, rumble,
feature reports and multiple-controller behavior remain
unverified.

Third-party attribution and descriptor redistribution
considerations are documented in the corresponding proposal.

## 10. Persistent installation and rollback

Persistent installation is not required for compilation
or static validation.

The working Alpha3-derived experiment used both extensions
in /Library/Extensions and a local LaunchDaemon invoking
kmutil load at startup.

Automatic loading after reboot was verified on the
reference installation.

This was a local workaround, not an upstream installer.

Do not overwrite existing extensions without preserving
their original contents and identifying their provenance.

Before removing an experimental installation:

1. Disable any locally created automatic-loading mechanism.
2. Restore any previously installed extensions.
3. Remove only files belonging to the experimental setup.
4. Reboot and verify that the experimental extensions
   are no longer loaded.
5. Use the prepared recovery environment if startup fails.

Do not force-unload an active experimental receiver.

A complete uninstall and recovery procedure for the
Alpha6 proposals has not yet been validated.

Do not use the historical kextcache or NVRAM instructions
as a modern macOS recovery procedure.

A broad kmutil install --update-all attempt failed on
the reference system and is not recommended here.

## 11. Outstanding validation

- Runtime testing of the exact Alpha6 patches.
- Runtime testing of the optional HID profile selection.
- Repeated physical receiver disconnection and reconnection.
- Concurrent callback and shutdown stress testing.
- Multiple wireless controllers.
- Rumble and feature reports.
- Compatibility with earlier macOS versions.
- Standard macOS installations without OCLP.
- Complete installer and rollback validation.

## 12. AI disclosure

This documentation was prepared with the assistance of
OpenAI ChatGPT.

The contributor personally performed the compilation,
hardware testing and verification on the physical test system.
