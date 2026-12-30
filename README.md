# VIP Motion — Android source project

This ZIP is an Android Studio/Gradle source project, not a compiled APK.

## Included screens and tool panels
- Home screen branding: VIP Motion / Edit by Arun Nishad
- Supplied logo resources for launcher icon and in-app header
- New Video and Edit Photo media pickers
- Projects screen that reopens the last imported media URI when Android permission remains available
- Editor preview area and timeline UI
- Trim range setup and a basic Media3 MP4 export path
- Tool panels: Trim/Split/Crop, Audio & Music, Text & Fonts, Video Effects,
  VIP Effect, Body Effects, Photo Effects, Overlay, Filters, Adjust,
  Speed & Reverse, Transitions, Auto Captions, Background Remove,
  Canvas/Ratio, Export settings
- VIP Effect catalog with 50 original preset names/recipes
- GitHub Actions workflow for attempting a debug APK build

## Functionality status — read before building
The project is NOT a finished professional editor. Several tools are currently
UI/catalog panels only. In particular, most effects, split/crop, speed/reverse,
transitions, overlays, audio mixing, body tracking, AI background removal,
auto captions, template rendering, and full timeline editing do not yet process
media. The VIP Effect entries are preset definitions/catalog recipes and are
not rendered onto video yet. Export resolution/FPS choices are not wired to
encoding. The basic trim/export path has not been compiled or device-tested.

A GitHub Actions build can reveal build errors, but a successful APK build does
not mean all editing tools work. Install and test on an Android device before
sharing. Do not publish this as a complete editor until the missing processing
engines have been implemented and tested.

## Build
1. Upload the contents of this folder to a GitHub repository (keep `.github/workflows/build-apk.yml`).
2. Open the repository's Actions tab and run `Build VIP Motion APK`.
3. Download the `VIP-Motion-debug-APK` artifact if the workflow succeeds.
4. Test the APK on an Android device.
