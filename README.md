# Apple Dev Skill
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/ohlulu/Apple-Dev-Skill/blob/main/LICENSE)

Expert Apple platform development guidance for any AI coding tool that supports the [Agent Skills open format](https://agentskills.io/home) — UIKit patterns, Xcode/Tuist project setup, and Swift coding conventions for app development.

## Who this is for
- Teams building or maintaining UIKit-based iOS/iPadOS apps
- Developers setting up Xcode projects with Tuist, XcodeGen, or pure Xcode
- Anyone reviewing Swift code in an Apple app context

## How to Use This Skill

### Option A: Using skills.sh
```bash
npx skills add https://github.com/ohlulu/Apple-Dev-Skill --skill apple-dev-skill
```

### Option B: Using pi package manager
```bash
pi install https://github.com/ohlulu/Apple-Dev-Skill
```

### Option C: Manual install
1. Clone this repository
2. Install or symlink `apple-dev-skill/` following your tool's skills installation docs

## What's Inside

46 references behind one Topic Router. They load on demand, so your agent reads only what the task needs. The router in [SKILL.md](apple-dev-skill/SKILL.md) lists when to read each one.

| Area | Examples |
|------|----------|
| Lists and images | row controllers, diffable data sources, cell image loading, resizing |
| Motion | animation defaults, implicit animations, hero and card transitions |
| Layout and controls | self-sizing, shadows and clipping, keyboard avoidance |
| Navigation, OS versions, devices | navigation bar, split view, iOS 26 and 27 changes, iPhone Duo |
| Code structure and testing | file structure, Swift style, composers, UI-test readiness |
| Localization and cloud | language picker, plurals, iCloud, Google Drive and Dropbox backup |
| Xcode, build, release | xcconfig, modules, Tuist, Makefile template, result checks, CLI signing |

Architecture advice is concrete (module layout, screen composers, row controllers) and comes with the conditions for using it. These are defaults; the conventions your project already has win.

## Skill Structure
<!-- BEGIN REFERENCE STRUCTURE -->
```text
apple-dev-skill/
  SKILL.md
  references/
    alignment.md
    animated-image-playback.md
    animation.md
    app-extension-targets.md
    associated-objects.md
    build-phases.md
    card-zoom-transition.md
    cell-image-loading.md
    cli-distribution-signing.md
    cloud-backup-providers.md
    composer.md
    compound-cell-row-animation.md
    device-udid.sh
    diffable-data-source.md
    file-structure.md
    icloud-ubiquity.md
    image-resizing.md
    implicit-animations.md
    ios-26-behavior-changes.md
    ios-27-behavior-changes.md
    iphone-duo.md
    keyboard-avoidance.md
    label-wrapping.md
    list-composition.md
    localization-bundle-discovery.md
    localized-formatting.md
    makefile.md
    Makefile.template
    modular-architecture.md
    navigation-bar-appearance.md
    overflow-detection.md
    photo-picker.md
    popover-tooltip.md
    self-sizing.md
    shadow-and-clipping.md
    size-change-traps.md
    split-view-controller.md
    step-transition-sizing.md
    swift-style.md
    tab-bar-action-button.md
    testing.md
    tuist-spm-integration.md
    uibutton-configuration.md
    uiview-representable.md
    xcconfig.md
    xcode-close.applescript
    xcode-project-setup.md
    xcodebuild-error-detection.md
    zoomable-image-preview.md
```
<!-- END REFERENCE STRUCTURE -->

## Migration from UIKit Expert Skill

This skill was previously named `uikit-expert-skill`. It now also includes content from `xcode-skill` and `swift-coding-style`. If you had the old skill installed, uninstall it and install this one.

## Contributing

Contributions welcome — fix incorrect guidance, add modern APIs, expand reference coverage. Keep content focused on Apple app development.

## License

MIT License. See [LICENSE](LICENSE) for details.
