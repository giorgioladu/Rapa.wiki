**Rapa** use WiFiDog Protocol V1 for dialog with WifiDog gateway
for more info [WiFiDogProtocol_V1](http://dev.wifidog.org/wiki/doc/developer/WiFiDogProtocol_V1)

*  login.py This is the script the user will be sent to for login
* portal.py This is the script the user will be sent to after a successfull login ( at this time a simply redirects to google.com)
* gw_message.py This is the script the user will be sent to upon error to read a readable message
* ping.py This is the wifidog **ping** protocol, currently responds with "Pong". In the future it will save in a database the information of the Node
* auth.py  This is the wifidog **auth** protocol, support **Login**, **_Alive_** and **Logout**