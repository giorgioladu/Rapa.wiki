# Configuration
After you have successfully installed wifidog, edit /etc/wifidog.conf and do the following changes:

`
AuthServer {

    Hostname your host
    SSLAvailable no
    HTTPPort 80
    Path /<auth_path/
    LoginScriptPathFragment login.py?
    PortalScriptPathFragment portal.py?
    MsgScriptPathFragment gw_message.py?
    PingScriptPathFragment ping.py?
    AuthScriptPathFragment auth.py?
}
`
<br>
**auth_path** is the folder visible from lighttpd where the rapa is stored
<br>
**your host** is the machine ip or name where is the Auth server.
<br>
**Check that the http server properly handle the python file**
<br>
the necessary python libraries are:
* pyrad
* cgi (for $post and $get )
* django ( for store user session)
