# AquaVision films

Film catalog for the Cinema in the AquaVision vision-training app, served
with GitHub Pages:

- Catalog: https://clerancebae.github.io/aquavision-films/catalog.json
- Licences and credits: [LICENSES.md](LICENSES.md)

Only openly licensed or public-domain films are listed. Each catalog entry
has its credit and licence, which the app shows during the film.

## Adding a film

1. Confirm the licence on the official page and add a row to LICENSES.md.
2. Re-encode for streaming (fast start, about 1 Mbit/s):
   `ffmpeg -i in.mp4 -vf scale=-2:480 -c:v libx264 -crf 26 -preset slow -pix_fmt yuv420p -c:a aac -b:a 96k -movflags +faststart films/<id>.mp4`
3. Add it to catalog.json (`id`, `url`, `bytes`, `title.en/tr`, `credit`, `license`).
4. Keep each file under 100 MB (GitHub limit).
