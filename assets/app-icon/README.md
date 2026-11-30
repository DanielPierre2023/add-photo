# ADD Photo app icon

The ADD brand mark for ADD Photo, made by ADD Individual Solutions Ltd: the letters "ADD" in white
over a gold bar, on a rounded navy tile, in the ADD brand colours (navy `#0504AA`, gold `#E8A731`
fading to `#C48A18`), with the app's own label, **PHOTO**, in gold capitals under the bar so the ADD
apps can be told apart in ADD Launcher. Every ADD app uses the same mark with its own label. It
replaces the earlier plain ADD mark, which is not part of this fork.

The letters ("ADD" and the label) are outlines of glyphs from **Fraunces** ExtraBold (800), converted
to paths so no font is embedded or needed at runtime. Fraunces is Copyright 2020 The Fraunces Project
Authors (github.com/undercasetype/Fraunces) and licensed under the SIL Open Font License 1.1, which
allows its glyphs to be used in artwork such as logos and icons. The icon itself is covered by the
repository's MIT OR Apache-2.0 license; the ADD name and mark are ADD Individual Solutions Ltd's.

## Label

The label is drawn from Fraunces ExtraBold outlines (overlaps removed with fontTools), cap height
46 units, letter spacing 0.14 em, baseline at y = 374, centred, at most 300 units wide (longer
labels shrink to fit), fill `#E8A731`. The mark ("ADD" and the bar) is moved up 44 units so the
whole group stays centred on the tile. At 16–24 px a label is unreadable, so those sizes use the
plain mark.

## Files

- `add-photo.svg`: the master SVG with the PHOTO label (512 grid, corner radius 110), also the
  hicolor scalable icon.
- `add-photo-small.svg`: the plain ADD mark without a label, rendered for the 16–24 px sizes.
- `add-photo-1024.png`, `add-photo.ico` (16–256 px), `add-photo.icns`: renders for the platforms.
- `add-photo-small-128.png`: the plain mark at 128 px for the in-app title-bar mark, drawn
  under 32 pt.
- `hicolor/<size>/apps/com.addindividualsolutions.add-photo.png`: Linux theme icons, 16–512 px.
- `add-photo-nightly*`: the Nightly channel's variant, the same labelled mark on a darker navy
  tile (`#02015C`).

All renders come from the same geometry as the SVG (`packaging/icons.sh`).
