# Getting Started
Before starting this tutorial, make sure you have completed the [Installation](Installation) steps.

### Setup Tutorial
Create an empty project directory. You should make sure this is accessable by your browser.

You can test if installation was succesful by creating a small test.js file containing the following:
```javascript
    var jsDAV_Server = require("jsDAV/lib/DAV/server");
    console.log("jsDAV " + jsDAV_Server.VERSION + " is installed.");
```
Next, create two directories called 'data' and 'public'. We're going to use the 
'public' directory to share files through WebDAV, 'data' is for other information. 
Make sure both folders are writable by the server. 
Depending on your choice of operating system this could be 'www-data', 'apache', 
'httpd' or the 'nobody' user. If you're running a NodeJS server, you're free to 
take your pick!

If you're not sure how to do this, please consult your system administrator.

Next, we're going to create the server.js file. This is an example of such a file:
```javascript
var jsDAV = require("jsDAV/lib/jsdav");
// setting debugMode to TRUE outputs a LOT of information to console
//jsDAV.debugMode = true;
var jsDAV_Locks_Backend_FS = require("jsDAV/lib/DAV/plugins/locks/fs");

jsDAV.createServer({
    node: __dirname + "/../test/assets",
    locksBackend: jsDAV_Locks_Backend_FS.new(__dirname + "/data")
}, 8000);
```
### Client Setup
Now you have your jsDAV installation running. You can open it up in the browser 
to see if everything went as expected. The following error should be displayed:

    <?xml version="1.0"?>
    <d:error xmlns:d="DAV:" xmlns:a="http://ajax.org/2005/aml">
        <a:exception>jsDAV_Exception_NotImplemented</a:exception>
        <a:message>GET is only implemented on File objects</a:message>
        <a:file/>
        <a:line/>
        <a:jsdav-version>0.1.2</a:jsdav-version>
    </d:error>

If you see anything else, something went wrong during setup. Now you can connect 
to the WebDAV server using your client. For more details, check the Client-specific pages:

[OS/X Finder](Finder)  
[Microsoft Windows Web Folders](Windows)  
[DavFS](DavFS)  
CyberDuck  
[BitKinex](BitKinex)  
[Gnome](Gnome)  
[KDE](KDE)  
NetDrive  
[OpenOffice/ LibreOffice](OpenOffice)  
[Microsoft Office Client](Microsoft-Office-Client)  
[Transmit](Transmit)
[curl](commandline)

### Troubleshooting
WebDAV servers can be hard to debug, because the error messages reported by clients 
are often generic and cryptic. It is highly recommended to use a debugging proxy 
to find out whats going on over the wire. If your application returns an error, 
the debugging proxy is the tool to reveal it.

Some tools:

  * [Charles](http://www.charlesproxy.com/) (free trial available)  
  * [HTTPScoop](http://www.tuffcode.com/) (Recommended for OSX users!)
  * [Wireshark](http://www.wireshark.org/)

### Thats it
Well, almost.. This WebDAV folder is wide open, everybody can read and write. 
Implement HTTP authentication to lock it down.

### Next steps
The VirtualFilesystems manual describes how to create your own dav shares.  
The TemporaryFileFilter manual describes how to deal with the various temporary 
files editors and clients tend to create.  

  * [Add Authentication](Authentication)

*Based on the original document at http://code.google.com/p/sabredav/wiki/GettingStarted*
