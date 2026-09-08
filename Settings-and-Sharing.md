# Settings and sharing

The Qt settings dialog exposes the implemented application settings:

- Application: system/light/dark color scheme.
- Sharing: global sharing switch plus Discord, HTTP POST, and standard IRC endpoints.
- Anime List: title language and synchronization.
- Library: add/remove episode search folders.
- Recognition: polling interval (250–60000 ms).
- Media players: enable/disable known players and browsers, and maintain extra
  MPRIS identity/service exclusions without losing unknown saved entries.
- Advanced: HTTP proxy address and credentials, with address validation.
- Cache: rebuild the recognition index, release images from memory, and open
  the on-disk image cache folder.

Accounts retains its authentication/synchronization actions. Torrents,
Downloads, and Filters open the existing torrent configuration dialog, which
saves independently. Opening that dialog does not apply pending edits in the
main settings dialog.

Streaming pages and sharing backends are now real Qt integrations. On Linux,
MPRIS metadata can provide either a local file or an HTTP(S) page/title. The
Windows-only mIRC DDE protocol remains unavailable; the port uses standard IRC
when configured.


## Applying settings

Use **OK** to save or **Cancel** to discard pending changes. Theme changes take effect immediately; proxy changes take effect after restarting. Library folders reload immediately; existing list views may need reopening after changing title language.

## Sharing

Sharing has a global switch and individual Discord, HTTP POST, and standard IRC settings. Backends are disabled individually by default. Discord can show the current episode; HTTP and IRC announce completed episodes. Disabling global sharing clears Discord presence and prevents HTTP/IRC announcements.

## Cache maintenance

Recognition-index rebuilding and releasing images from memory do not delete the anime database, account credentials, or images on disk. The cache page also opens the image-cache folder.
