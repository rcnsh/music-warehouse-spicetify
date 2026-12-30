# music-warehouse-spicetify

Setup, structure and tests are in the README. This file covers working against the real Spotify client.

This repo is public: never commit a real warehouse URL or token.

## Testing in the real client

- Quit Spotify, then `open -a Spotify --args --remote-debugging-port=9333` and drive it with playwright-core `connectOverCDP`. Use 9333, not 9229, which `wrangler dev`'s inspector uses. End scripts with `process.exit`, not `browser.close()`.
- `spicetify apply` relaunches Spotify without the flag, so quit and relaunch again after it.

## Client APIs (seen on Spotify 1.3.5)

- GraphQL (`Spicetify.GraphQL.Definitions`): artist images come from `fetchExtractedColorAndImageForArtistEntity` (`{uri}`). `searchArtists` doesn't exist; use `searchModalResults`, which fails without `includeAuthors`. The wrapper throws "Cannot destructure property 'name'" on a bad uri or missing variables.
- Playlists: `Spicetify.Platform.RootlistAPI.createPlaylist(name, {before: "start"})` returns the uri, or `null` on failure rather than throwing. `PlaylistAPI.add(uri, uris, {before: "start"})` and `PlaylistAPI.setAttributes(uri, {description})` throw. `RootlistAPI.remove([{uri}])` deletes one.
- To find other signatures, search `/Applications/Spotify.app/Contents/Resources/Apps/xpui/xpui-modules.js` with Python `str.find`; `grep -o '.{0,N}…'` over that file hangs.
