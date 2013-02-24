# Microsoft Windows information

### Connecting with Windows Vista
  1. Open 'Computer' from your start menu or desktop  
  2. Open the 'Map network drive' wizard  
  3. Enter the full http:// address to your webdav installation  

Note: You may need to install [Software Update for Web Folders (KB907306)](http://www.microsoft.com/downloads/details.aspx?FamilyId=17C36612-632E-4C04-9382-987622ED1D64&displaylang=en)
to avoid the following error: "The folder you entered does not appear to be valid".

### Connecting for Windows XP / IE 6
  1. Open up Internet Explorer  
  2. Press File, Open and fill in the full url  
  3. Check the "Open as Web Folder" setting  
  4. Press Ok  

### Implementor notes
Microsofts windows' WebDAV implementation requires the WebDAV service to sit at 
the root of a domainname. There's no way you can connect to a url deeper in the 
WebDAV structure, because it will traverse every part of the path and make PROPFIND 
requests. So you have to make absolutely sure you have SabreDAV installed on a root 
url. If you are using apache, you can use mod_rewrite to map every single request to 
your WebDAV server.

Windows XP has even more quirks, and will treat the root of your WebDAV server as 
if it was connecting to an SMB server. You'll notice that when you're connecting, 
you will only see directories the root folder and they have icons similar to 
windows shared folders. You can only really perform operations within subdirectories 
on your root. So, in short:

**If you want to enable Windows XP (and possibly Vista) clients to connect to your 
WebDAV share, make sure it is installed on the root of your domain, and make sure 
all operations happen within sub-directories of your share. The easiest way to do 
this is by simply creating a single top-level /dav/ directory**

It also appears that Windows does not support ports other than the default (80). 
Make sure your server is not running on a non-default http port.

### Mapping to a drive letter
Mapping to a drive letter is possible, and quite benefitial, as it integrates 
directly into your operation system. Normally connecting to WebDAV would not 
allow you to edit files directly, but it will only allow you to drag and drop 
from and into a webdav folder.

There are some restrictions to this however:

  * You absolutely need to connect to a directory on your webdav service. Connecting 
directly to the root of a domain will not work. (this might no longer be true for Windows 7).
  * Basic Auth will not work by default, using either no authentication at all or using 
Digest authentication will work. See [Authentication](Authentication)

You can then map a network drive by using the 'Map network drive' menu in Explorer, or type:  
    `net use * http://example.org/dav/`

### Protocol details
  * User agents:  
       * Vista: `Microsoft-WebDAV-MiniRedir/6.0.6000`  
       * XP: `Microsoft-WebDAV-MiniRedir/5.1.2600` and `Microsoft Data Access Internet Publishing Provider DAV 1.1` and `Microsoft Data Access Internet Publishing Provider Cache Manager`  
  * Vista doesn't include a request body when making PROPFIND requests
  * Windows Vista is a lot less broken, Windows 7 is even better.
  * Windows XP expects the HTTP response header when making an OPTIONS request : MS-Author-Via: DAV
  * Windows XP does not like whitespace in xml body responses for PROPPATCH and PROPFIND. Make sure you send back the xml response with no whitespace

### Translate
Windows sends along a 'Translate: f' header along with every request. The idea is 
that if you for example access a javascript file, and translate is set to 'f', you 
would retrieve the javascript source file. If translate is set to 't', the javascript
file should be run and the output should be returned.

This is currently irrelevant to jsDAV. I don't know how to trigger 'Translate: t' 
either, and i'd recommend against doing anything with it.

### Creating new files
Windows seems to perform the following actions when doing a PUT request:  
  1. Create an empty file using PUT  
  2. Lock the newly created file  
  3. PUT on the same file again with the actual file body  
  4. A PROPPATCH request  

### Microsoft Office
Microsoft Office (at least Office 2k) uses the user agent `Microsoft Data Access Internet Publishing Provider DAV`.
Little research has been done if this client behaves very different from the main 
windows client, but so far we've found one caveat.

MS Office uses HEAD to find out if collections exist if it wants to create a new 
collection. jsDAV throws back a 501 Not Implemented for this currently, which causes
MS office to think the resource does not exist, and creates the new collection.

WebDAV does not define HEAD and GET for collections, and the appropriate response 
would actually be 405 Method Not Allowed. Behaviour on 405 is currently unknown, 
but in the meantime we'll return '200 Ok' for HEAD requests on collections.

### Properties
Windows XP requires a special format for the getlastmodified dav property in the 
propfind response. An example is:
```xml
<d:getlastmodified xmlns:b="urn:uuid:c2f41010-65b3-11d1-a29f-00aa00c14882/" b:dt="dateTime.rfc1123">Sat, 26 Apr 2008 18:00:18 -0400</d:getlastmodified>
```

Windows XP requests the following webdav properties when making requests:  
  * name  
  * parentname  
  * href  
  * ishidden  
  * iscollection  
  * isreadonly  
  * getcontenttype  
  * contentclass  
  * getcontentlanguage  
  * creationdate  
  * lastaccessed  
  * getlastmodified  
  * getcontentlength  
  * resourcetype  
  * isstructureddocument  
  * defaultdocument  
  * displayname  
  * isroot

Windows (XP and Vista) introduces the following properties under the "urn:schemas-microsoft-com:" xml namespace:  
  * Win32CreationTime (example: Sat, 26 Apr 2008 20:38:50 GMT)  
  * Win32LastAccessTime (same format)  
  * Win32FileAttributes (example: 00002020) indicates the classic MS-DOS properties, such as 'read only, hidden, archive, system' and a couple of newer ones. Haven't located detailed docs yet  

### Authentication
HTTP Digest is support across the board. HTTP Basic auth can be used directly from 
within IE, but will not work by default if you're attempting to map a share to a 
drive letter, unless WebDAV is used over SSL.

Basic auth can be enabled if the following registry change is made:

Create a new registry key called `HKLM\SYSTEM\CurrentControlSet\Services\WebClient\Parameters\UseBasicAuth` and
Set the value to `1` (without quotes).
It was also reported that in certain cases `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\WebClient\Parameters\BasicAuthLevel` 
needs to be set to `2`  
  * [KB928692](http://support.microsoft.com/?scid=kb%3Ben-us%3B928692&x=21&y=17)
  * [KB841215](http://support.microsoft.com/kb/841215)

Save the following to a .reg file and open it to simplify patching the registry:
```
    [HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\WebClient\Parameters]
    "UseBasicAuth"=dword:00000001
    "BasicAuthLevel"=dword:00000002
```
In some cases Windows will incorrectly prepend the NT domain to the username with two backslashes. Example:  
```
MYDOMAIN\\username
```
The workaround for this is making the user go through all the login prompts 
(removing the NT domain), it will succeed after a while. It would also be possible 
to automatically detect and strip out these usernames but that could be problematic 
in relation to HTTP digest authentication.

### Character sets
Windows XP sends encoded characters in HTTP requests as ISO-8859-1. Possibly even 
CP-1252, but this has yet to be verified.

### Another locking bug
Normally windows unlocks files with the following header in the UNLOCK request:  
    `Lock-Token: <opaquelocktoken:98b0726b-b34f-4778-9c35-da3927b6fe36>`  
For some reason however, it will specify it incorrectly.  
    `Lock-Token: opaquelocktoken:98b0726b-b34f-4778-9c35-da3927b6fe36`  
In jsDAV there's a workaround for this behaviour.

### File size limitations
Windows has introduced a file size limitation of 50000000 bytes in a security update.

You may receive one of the following error messages while downloading a file 
from a WebDAV volume:  
  * "Cannot Copy FileName: Cannot read from the source file or disk" (Windows Vista or XP SP1 with security update 896426 installed)  
  * "Error 0x800700DF: The file size exceeds the limit allowed and cannot be saved." (Windows 7)  

The limitation can only be disabled on client side, by changing registry keys. See this article for detailed instructions.

### Windows 7 performance issues
Windows 7 has a serious performance issue with WebDAV volumes. By default, accessing 
WebDAV volumes on Windows 7 is very slow.

The issue can be solved by unchecking "Automatic Detect Settings" in IE8 / Tools / 
Internet Options / Connections / LAN Settings.

See [this article with further information](http://oddballupdate.com/2009/12/18/fix-slow-webdav-performance-in-windows-7/).

### {DAV:}displayname support
It was reported in earlier clients (XP at least, and perhaps Vista too) that sending 
back a displayname can cause the client to use the displayname instead of a url 
to access resources.

This will cause all kinds of bugs, so it's best to avoid `{DAV:}displayname` entirely. 
It was was reported that this bug was 'fixed' in Windows 7 by taking out support 
for `{DAV:}displayname` entirely.

### More information
greenbytes.de has a [good list](http://greenbytes.de/tech/webdav/webdav-redirector-list.html)
of information with detailed information about some of these bugs.

*Based on the original document at http://code.google.com/p/sabredav/wiki/Windows*
