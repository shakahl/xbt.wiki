# XBT Client by Olaf van der Spek

## Overview

XBT Client is a BitTorrent client written in C++. It's designed to offer high performance while consuming little resources (CPU and RAM).

Features:

*   Automatic, fast resume.
*   File queueing.
*   File priorities.
*   Global keyboard shortcut (Ctrl+Shift+Q) to show or hide the main window.
*   Integrated torrent maker.
*   Integrated UDP tracker.
*   Multi interface (command-line, graphical and web)
*   Multi platform (Linux and Windows).
*   Single window, multiple torrents.
*   Upload rate limit.
*   UPnP NAT port mapping.
*   Web frontend (PHP).

* * *

## Installing under Windows

1.  Download XBT Client from [http://sourceforge.net/project/showfiles.php?group_id=94951&package_id=113736](http://sourceforge.net/project/showfiles.php?group_id=94951&package_id=113736).
2.  Run the executable.
3.  Start the client via the start menu (Start - Programs - XBT Client) or by double-clicking on a torrent.

* * *

## Screenshots

![](screenshots/client_torrents.png)

<dl>

<dt>Hash</dt>

<dd>The SHA1 hash of the info key of the torrent.</dd>

<dt>%</dt>

<dd>Percentage complete</dd>

<dt>Left</dt>

<dd>Bytes left</dd>

<dt>Downloaded</dt>

<dd>Bytes downloaded since torrent was opened</dd>

<dt>Uploaded</dt>

<dd>Bytes uploaded</dd>

<dt>Down rate</dt>

<dd>Download rate</dd>

<dt>Up rate</dt>

<dd>Uploaded rate</dd>

<dt>Leechers</dt>

<dd>The number of leechers you're connected too. If it's shown as # / #, the second number is the total number of leechers reported by the tracker.</dd>

<dt>Seeders</dt>

<dd>The number of seeders you're connected too.</dd>

<dt>State</dt>

<dd>The state of this torrent. It can be running or sleeping. If it's sleeping, the tracker won't be contacted and pieces won't be send or received.</dd>

<dt>Name</dt>

<dd>The filename of this torrent. It's stored in \Documents and Settings\*\My Documents\XBT\Incompletes\</dd>

</dl>

![](screenshots/client_peers.png)

<dl>

<dt>Host</dt>

<dd>The IP address of this peer.</dd>

<dt>Port</dt>

<dd>The port.</dd>

<dt>%</dt>

<dd>Percentage complete. This might not be accurate for newer clients.</dd>

<dt>Left</dt>

<dd>Bytes left</dd>

<dt>Downloaded</dt>

<dd>Bytes downloaded</dd>

<dt>Uploaded</dt>

<dd>Bytes uploaded</dd>

<dt>Down rate</dt>

<dd>Download rate</dd>

<dt>Up rate</dt>

<dd>Upload rate</dd>

<dt>Direction</dt>

<dd>The direction of this link. L for locally initiated connections and R for remotely initated connections. If after an hour no Rs appear, you might want to open a port if your firewall or router.</dd>

<dt>Local Choked</dt>

<dd>No pieces will be send to this peer.</dd>

<dt>Local Interested</dt>

<dd>You'd like to have some pieces of this peer.</dd>

<dt>Remote Choked</dt>

<dd>This peer will not send pieces to you.</dd>

<dt>Remote Interested</dt>

<dd>This peer would like to have some pieces from you.</dd>

<dt>Peer ID</dt>

<dd>The peer ID of this peer.</dd>

</dl>

![](screenshots/task_manager.png)

<dl>

<dt>RAM usage</dt>

<dd>Less than 4 mbyte is being used right after startup of the client.</dd>

<dt>VM usage</dt>

<dd>Less than 1 mbyte is being used.</dd>

</dl>

![](screenshots/tray_tip.png)

![](screenshots/popup_menu.png)

<dl>

<dt>Explore</dt>

<dd>This will open \Documents and Settings\*\My Documents\XBT\Incompletes\ in Windows Explorer.</dd>

<dt>Files...</dt>

<dd>This will show the files inside this torrent and allow you to change the priorities of individual files.</dd>

<dt>Announce</dt>

<dd>This will send an extra announce to the tracker. Use this will care, as tracker bandwiddh is expensive.</dd>

<dt>Start</dt>

<dd>This will change the state of the torrent to running.</dd>

<dt>Stop</dt>

<dd>This will change the state of the torrent to sleeping.</dd>

<dt>Copy URL</dt>

<dd>Experimental</dd>

<dt>Paste URL</dt>

<dd>Experimental</dd>

<dt>Open...</dt>

<dd>This will allow you to open a new torrent. Another way to open a torrent is to double-click on it in Windows Explorer or to drag- and drop it from Windows Explorer to XBT Client.</dd>

<dt>Close</dt>

<dd>This will close a torrent.</dd>

<dt>Options...</dt>

<dd>This will show the options of this client.</dd>

<dt>Trackers...</dt>

<dd>This will allow you to enter usernames and passwords for trackers that require UDP authentication.</dd>

</dl>

![](screenshots/options.png)

<dl>

<dt>Admin port</dt>

<dd>The TCP port for administrators. On localhost, you can connect to this port with a web browser to view some status information.</dd>

<dt>Peer port</dt>

<dd>The TCP port for peers. Be sure to open this port in your firewall or router, otherwise other peers will have trouble to connect to you and your download rates will be lower.</dd>

<dt>Public IP address</dt>

<dd>Your public IP address. This is only required if you're running a tracker.</dd>

<dt>Upload rate</dt>

<dd>The upload rate limit. At most this number of bytes is send every second. Set this to a few kbyte below your connection speed.</dd>

<dt>Upload slots</dt>

<dd>The number of upload slots. At most this number of peers will be unchoked at once.</dd>

<dt>Seeding ratio</dt>

<dd>The seeding ratio limit. After you've uploaded more than limit * torrent size, the state will be changed to sleeping.</dd>

<dt>Files location</dt>

<dd>The location where downloads will be saved.</dd>

<dt>Tracker port</dt>

<dd>The UDP port for the tracker.</dd>

<dt>Peer limit</dt>

<dd>The peer limit. Use this limit if your firewall, router or operating system can't handle many open TCP connections.</dd>

<dt>Ask for location</dt>

<dd>When enabled, you'll be asked for a location where the download will be saved.</dd>

<dt>End mode</dt>

<dd>Use this if your download is 'stuck' at 99 % and you're out of patience.</dd>

<dt>Lower process priority</dt>

<dd>If the client uses too much CPU time, enable this option.</dd>

<dt>Show tray icon</dt>

<dd>If this option is enabled, you can minimize the client to the tray by pressing the Escape key. If it's disabled, the client will be minimized to the task bar.</dd>

<dt>Show advanced columns</dt>

<dd>This will show the columns Hash, Host and Port in the main window.</dd>

<dt>Start minimized</dt>

<dd>This will start the client in the minimized state.</dd>

</dl>