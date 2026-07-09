# GitHub Cleanup Notes

This package was prepared from the hosted website files for GitHub portfolio use.

## Removed / Excluded

### excluded directory/prefix
- Files/directories: 85
- Approx. size: 247.88 MB
- Examples:
  - `fonts/FontAwesome.otf`
  - `fonts/fontawesome-webfont.woff`
  - `fonts/fontawesome-webfont.svg`
  - `fonts/fontawesome-webfont.woff2`
  - `fonts/fontawesome-webfont.eot`
  - `fonts/fontawesome-webfont.ttf`
  - `presentation/index.html`
  - `presentation/img/`
  - `presentation/img/preview-37.jpg`
  - `presentation/img/preview-13.jpg`
  - `presentation/img/preview-28.jpg`
  - `presentation/img/preview-4.jpg`
  - `presentation/img/preview-48.jpg`
  - `presentation/img/preview-24.jpg`
  - `presentation/img/preview-36.jpg`

### sensitive/generated data
- Files/directories: 1
- Approx. size: 0.00 MB
- Examples:
  - `email.csv`

### system metadata
- Files/directories: 5
- Approx. size: 0.05 MB
- Examples:
  - `info/oya_aile/.DS_Store`
  - `info/.DS_Store`
  - `info/oya_art_images/.DS_Store`
  - `info/oya-koru/.DS_Store`
  - `info/oya_images/.DS_Store`

## Important

- Large video/audio files were removed to keep the repository suitable for GitHub.
- Generated data files such as `email.csv` were excluded.
- Production media can remain on the hosting/CDN side and be documented separately.
- Before deploying elsewhere, restore any required production-only media from the original hosting backup.
