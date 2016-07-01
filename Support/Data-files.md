### Location of Data files

Locations taken from [here](https://support.plex.tv/hc/en-us/articles/202967376-Clearing-Plugin-Channel-Agent-HTTP-Caches).  We want _Data_ not _Caches_.

### _Header_Dict_ and _Domain_Dict_ Location Info

Below is the location for the _Header_Dict_ file. The _Domain_Dict_ file is located is the same directory.

#### Windows
On Windows, the content is located inside of the user directory.

    %LOCALAPPDATA%\Plex Media Server\Plug-in Support\Data\com.plexapp.plugins.kissnetwork\Header_Dict

#### OS X
Using the Finder's "Go" menu, select Go To Folder... then enter the following in the dialog box that pops up:

    ~/Library/Application Support/Plex Media Server/Plug-in Support/Data/com.plexapp.plugins.kissnetwork/Header_Dict

#### Linux
In general, the Plug-In Support folder for the various Linux versions of Plex Media Server will be found under:

    $PLEX_HOME/Library/Application Support/Plex Media Server/Plug-in Support/Data/com.plexapp.plugins.kissnetwork/Header_Dict
