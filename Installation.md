# Installation

* **Open Internet Service Manager** - From your server’s desktop, launch the Internet Services Manager (usually located at Start->Programs->Administrative Tools->Internet Services Manager)
* Click the [+] to the left of the server name
* Right-click on "DotNetNuke" (or whatever you may have renamed your DNN App), and click on "Properties"
* **Locate the Custom Errors Tab** - Click on the Custom Errors tab (See Image below)

![](http://www.watchersnet.de/Portals/0/screenshots/dnn/Choice404.png)

* Click on the 404 HTTP Error then click "Edit Properties".

![](http://www.watchersnet.de/Portals/0/screenshots/dnn/Choice404Url.png)

* Use Message Type URL and Enter **/DesktopModules/WatchersNET.UrlShorty/Redirect.aspx**  as URL and click OK. Keep clicking OK to dismiss the windows, then close the IIS window. 