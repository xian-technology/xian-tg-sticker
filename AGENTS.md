# Xian Telegram stickers

Read README.md for the pack layout. This repository contains media and documentation. No build is needed.

- Keep each numbered WebM in Stickers/ paired with the same basename in Source/Sheets/ and Emoji-guide.txt.
- Preserve the two original logo assets. See Source/Production.txt for animation timing and how the logo overlays are applied.
- For changed media, decode with libvpx-vp9 and check for a visible animation, transparent margins and a clean loop on light and dark backgrounds.
- Check 512 × 512 dimensions, silent VP9 video, 24 fps, a duration up to three seconds and a size under 256 KB. Refresh Source/QA.csv and the gallery when media changes.
- Keep the Telegram link tied to a confirmed published pack. Publishing a pack or editing it requires authorization from the owner.
