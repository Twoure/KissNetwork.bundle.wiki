### Preferences

##### Simple UI
- Remove all sub list in favor of one list per section sorted by the [Sort List by...](#sort-list-by) option.

---
##### Sort List by...
- Set list order for "All", "Alphabets", "Country", "Genres", "Movies", "Ongoing", and "Completed"

---
##### View Anime, Cartoon, Comic, Drama, Manga
- If site enabled then it will be availible in the Channel for viewing. This includes Bookmarks and Searching.

---
##### Preferred Video Server
- Select a Default Video Server from the drop-down list
- Currently supported servers: KissNetwork(_default_), [Openload](https://openload.co/), ~~[Stream](https://stream.moe/)~~
  - Default behavior: Use GoogleVideo links when available, otherwise try using the provided links
  - If a server other than _KissNetwork_ is selected: Use selected video server, and default to GoogleVideo links when selected server fails.

---
##### Search all sites together
- **Enabled:** Check all sites before results are returned.  This will removed categories with empty results but will slow down search when sites preform a header refresh.
- **Disabled(_default_):** Do not search all sites at once, instead check a site only when asked.

---
##### Hide "Clear Bookmarks"
- **Enabled:** Hide the _Clear Bookmarks_ function within Main Bookmarks menu and sub-menus
- **Disabled(_default_):** Allow the _Clear Bookmarks_ function within Main Bookmarks menu and sub-menus

---
##### Use "Custom Bookmarks Backup Path"
- **Enabled:** Use [Custom Bookmarks Backup Path](#custom-bookmarks-backup-path) to store bookmark backup json files
- **Disabled(_default_):** Use default path, located within the channel's support directory

---
##### Custom Bookmarks Backup Path
- Custom user path to save bookmark backup json files
- Plex must have read/write permissions to use an external directory, otherwise backup path will fallback to default location

---
##### Force Redirect (disables remote play)
- **Enabled:** Turns On URL Redirect Function, making PMS follow the URL Redirect.
  - Follows URL through its redirect and returns the final URL
  - _GoogleVideo_ Links: expand around PMS IP rendering unusable outside of local network _(i.e. remote play disabled)_
- **Disabled(_default_):** URL Redirect is handled by client

---
##### Force Transcoding (enables remote play)
- Openload/Stream.moe videos have a hash tied to the PMS server IP.  Enable to watch Openload/Stream.moe videos outside the PMS local network.
- **Enabled:** Videos will be transcoded by PMS and available for use outside the servers network
  - Resolution will depend on available streams and client settings
  - Overrides [Force Redirect](#force-redirect-disables-remote-play), because PMS will properly handle any URL Redirects
- **Disabled(_default_):** Transcoding depends on client's settings/support

---
##### Allow Adult Content
- **Enabled:** Allows Adult Content to be viewed
- **Disabled(_default_):** Checks against contents _Genre_ list for adult themed genres. Current [block list](https://github.com/Twoure/KissNetwork.bundle/blob/master/Contents/Code/__init__.py#L51).
  - Will provide a popup whenever an Adult themed video/comic/manga is accessed providing feedback as to why the content is blocked
  - Fails with KissCartoon because it does not have Adult themed _Genres_ but does have Adult content

---
##### Enable Developer Tools
- **Enabled:** Show Developer Tools Menu located in About / Help section
- **Disabled(_default_):** Developer Tools Menu remains hidden
- Is only available to PMS admin regardless of enabled/disabled

---
##### Auth Admin Through Plex.tv
- Authenticate admin user through Plex.tv if Plex Media Server does not have Plex Home enabled
- **Enabled:** Auth against `https://plex.tv/user/account`
  - Use if PMS is _NOT_ setup as _Plex Home_
  - If plex.tv is down then this authentication will fail, locking the admin out from channel [Preferences](#preferences), [Updater](updater), and [DevTools](#developer-tools) section
    - If this happens, open `Plug-in Support/Preferences/com.plexapp.plugins.kissnetwork.xml` and set `plextv` section to `false`. Save and exit file.
    - **Note 1:** if PMS is not setup as _Plex Home_ then admin features will now be available to all shared users
    - **Note 2:** when plex.tv comes online again, make sure to re-enable _Auth Admin Trough Plex.tv_ to ensure shared users are not allowed admin access
- **Disabled(_default_):** Auth against `http://127.0.0.1:32400/myplex/account`
  - Use when PMS is setup as _Plex Home_
  - **Note:** If PMS _NOT_ setup as _Plex Home_ then all shared users will have admin access
- If using Plex Web Client on Host Server Machine and not signed-in, then no Plex Token will be available to authenticate.  In this use case, the assumption is you are the admin so the channel will treat you as such.

---
##### Update Channel
- Select channel to track updates from.  Updater caches the Github request URL for 12 hours.
- Update button visible only to PMS admin and when update avalible.
- **Stable(_default_):** Tracks the latest release, same as the old updater
- **Development:** Tracks the latest commit within the [dev](https://github.com/Twoure/KissNetwork.bundle/tree/dev) branch

---
##### Enable Debug Logging
- Turn on extra logging for debugging purposes
