# Autostart FeedReader Daemon from Flatpak (WIP)

1. open Tweak Tool and select: Startup Applications
2. Add FeedReader from the application list.
3. Edit the desktop file that just got added from Tweak Tool: _org.gnome.FeedReader.desktop_ in $HOME/.config/autostart/

Using gedit:
`gedit $HOME/.config/autostart/org.gnome.FeedReader.desktop`

4. In _[Desktop Entry]_ -> "Name", replace "FeedReader" with : FeedReader Daemon
5. In _[Desktop Entry]_ -> "Exec", replace --command=feedreader with: --command=feedreader-daemon

here is an example:

    [Desktop Entry]
    Name=FeedReader Daemon
    GenericName=RSS Client
    Comment=Read feeds from web services
    Categories=Network;Feed;
    Exec=/usr/bin/flatpak run --branch=master --arch=x86_64 --command=feedreader-daemon --file-forwarding org.gnome.FeedReader @@u %U @@ 
    Icon=org.gnome.FeedReader
    Terminal=false
    Type=Application
    X-GNOME-UsesNotifications=true
    X-GNOME-Gettext-Domain=FeedReader
    X-GNOME-Keywords=
    Actions=AboutDialog;
    MimeType=x-scheme-handler/feedreader;
    X-Flatpak=org.gnome.FeedReader
    
    [Desktop Action AboutDialog]
    Exec=/usr/bin/flatpak run --branch=master --arch=x86_64 --command=feedreader org.gnome.FeedReader --about 
    Name=About FeedReader

Note:
you should not change --branch --arch 