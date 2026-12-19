FOOTBALL CAREER - deploy folder
===============================

TO PUBLISH
  1. Go to https://app.netlify.com/drop
  2. Drag this WHOLE FOLDER onto the page (the folder, not the files)
  3. It gives you a URL straight away

WHAT IS IN HERE
  index.html    the whole game (code in one file)
  art/          v2 pixel art: characters, buildings, props, interiors, grass, stadium
  *.png         older sprites and tiles the game still uses
  CREDITS.md    Kenney (CC0) and PixelLab credits
  manifest.json, sw.js, icon-*.png  home screen install and offline cache
  netlify.toml  stops Netlify caching index.html and sw.js, so redeploys show up

NOTES
  DEBUG_MODE near the top of index.html: true shows the TEST button and debug tools.
  Set it to false for the public build.
  Keep the folder structure as is, index.html loads art/ by relative path.

ON A PHONE
  Open the URL in Safari or Chrome, then Share > Add to Home Screen.

WHEN YOU REDEPLOY
  Open sw.js and bump the version, for example 'football-v1' to 'football-v2'.
