# Open Graph image font

`NotoSans-Regular.ttf` is the Noto Sans (v27, Latin) regular face that `next/og` bundled as its
default up to Next 16.1.6. `opengraph-image.tsx` and `twitter-image.tsx` load it explicitly so the
link-preview image no longer changes typeface when Next changes its default (it switched to Geist
in 16.5.1).

Noto Sans is licensed under the SIL Open Font License 1.1 (https://openfontlicense.org). The file is
unmodified.
