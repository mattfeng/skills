---
name: macos-app-icons
description: Package, replace, or troubleshoot macOS application icons, including ICNS encoding and garbled icons in Finder list view. Use when integrating icon artwork into an app bundle or its build pipeline.
---

# macOS app icons

Make the icon work at small Finder sizes as well as in large previews. Preserve
the user's chosen artwork and the project's existing packaging approach.

## Encoding rule

For an ICNS pipeline, generate a standard `.iconset` and compile it with Apple's
`iconutil` on macOS. Keep an existing asset-catalog pipeline when the project
already uses one; do not introduce ICNS unnecessarily.

Do not hand-assemble an ICNS by wrapping every resized PNG in a chunk. PNG data
in `icp4`/`icp5`/`icp6` entries can render as scrambled pixels inside app bundles,
even when standalone previews, dimensions, and PNG checksums all pass. This
particularly affects the 16px and 32px icons used in Finder list view.

For diagnosis, compatible small representations include `is32` + `s8mk` (16px)
and `il32` + `l8mk` (32px), or `ic04`/`ic05` with encoded ARGB on supported macOS
versions. These require specific pixel encodings; renaming a PNG chunk is not a
fix. Prefer regenerating from the artwork with native tools.

## Native packaging

Use the source PNG as the maintained artwork. Inspect its dimensions and alpha
channel; keep the canvas square and preserve intended transparency. When new
artwork is requested, use the available image-generation workflow and honor
the user's design choices. Monochrome and abstract are design preferences,
not requirements for all icons.

For a project without an existing icon compiler, adapt this build fragment:

```bash
# Set icon_source to the artwork and bundle_resources to the unsigned app's
# Contents/Resources directory before this fragment.
icon_work_dir="$(mktemp -d)"
iconset_dir="${icon_work_dir}/AppIcon.iconset"
mkdir -p "${iconset_dir}" "${bundle_resources}"

for icon_size in 16 32 128 256 512; do
    sips --resampleHeightWidth "${icon_size}" "${icon_size}" "${icon_source}" \
        --out "${iconset_dir}/icon_${icon_size}x${icon_size}.png" >/dev/null
    retina_size=$((icon_size * 2))
    sips --resampleHeightWidth "${retina_size}" "${retina_size}" "${icon_source}" \
        --out "${iconset_dir}/icon_${icon_size}x${icon_size}@2x.png" >/dev/null
done

iconutil --convert icns "${iconset_dir}" \
    --output "${bundle_resources}/AppIcon.icns"
```

The ten filenames distinguish logical sizes from Retina pixel sizes: for
example, `icon_16x16@2x.png` is 32 by 32 pixels. Let the caller manage temporary
directory cleanup and propagate conversion failures.

Set `CFBundleIconFile` in the bundled `Info.plist` to `AppIcon.icns`, or the
actual chosen filename. Generate and embed the icon before code signing.
Integrate this into the normal build so future artwork changes cannot leave a
stale binary icon. Rebuild through that pipeline instead of patching a signed
app bundle in place.

If native macOS tools are unavailable, prepare the artwork and build changes
and report native compilation/rendering as unverified. Do not substitute an
improvised encoder to claim completion of native verification.

## Verification and diagnosis

- Inspect the icon and plist in the actual built `.app`, not just the source
  asset. Confirm the resource exists, the plist points to it, and it was included
  before signing.
- On macOS, extract the bundled icon with `iconutil --convert iconset` into a
  fresh directory. Check for all ten standard/Retina files and their pixel sizes.
  Inspect the extracted 16px and 32px images in particular.
- When host access and execution are permitted, check Finder list view as well
  as a large preview. A successful parse, valid checksum, or large preview does
  not prove that Finder decodes the small representations correctly.
- If only small icons are broken, inspect their chunk types and payload encoding
  first. Check that the built bundle has the updated resource before attributing
  the problem to Finder caching. Do not reset caches or restart Finder by default.
- Respect repository restrictions on running builds, scripts, and applications.
  State separately which static checks passed and whether native compilation or
  Finder rendering was actually verified.

Background: [Chromium's ICNS compatibility notes](https://chromium.googlesource.com/chromium/src/+/main/docs/mac/icons.md)
document the small-icon scrambling issue and compatible RGB/mask entries.
