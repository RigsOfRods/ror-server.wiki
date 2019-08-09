RoR server supports scripting in [AngelScript](https://www.angelcode.com/angelscript/) language. You can run them via config file or command line arguments, see [README](https://github.com/RigsOfRods/ror-server/blob/master/README.md) and [documentation](https://github.com/RigsOfRods/docs.rigsofrods.org/blob/gh-pages/gameplay/multiplayer-server-setup.md)

This document describes server script API.

# Terminology

* **UID** ~ User ID

# Global properties

`ServerScriptClass server` ~ see below.

# Constants

`const int TO_ALL` ~ for functions that receive an UID for sending something

# Enumerations

`ServerType` ~ for the `server.serverMode` attribute (see `ServerScriptClass`)
* `SERVER_LAN`
* `SERVER_INET`
* `SERVER_AUTO`


`broadcastType` ~ publish mode enum for the playerChat callback
* `BROADCAST_AUTO` ~ Do not edit the publishmode (for scripts only)
* `BROADCAST_ALL` ~ broadcast to all clients including sender
* `BROADCAST_NORMAL` ~ broadcast to all clients except sender
* `BROADCAST_AUTHED` ~ broadcast to authed users (bots)
* `BROADCAST_BLOCK` ~ no broadcast


`authType` ~ authorizations, see RoRnet protocol
* `AUTH_NONE` ~ no authentication
* `AUTH_ADMIN` ~ admin on the server
* `AUTH_RANKED` ~ ranked status
* `AUTH_MOD` ~ moderator status
* `AUTH_BOT` ~ bot status
* `AUTH_BANNED` ~ banned
* `AUTH_ALL`


`serverSayType` ~ This is used to define who says it, when the server says something
* `FROM_SERVER`
* `FROM_HOST`
* `FROM_MOTD`
* `FROM_RULES`

# Classes

`ServerScriptClass` ~ main interface with the server, available as global variable `server`, see above.
* `void Log(const string &in)`
* `void say(const string &in, int uid, int type)`
* `void kick(int kuid, const string &in)`
* `void ban(int buid, const string &in)`
* `bool unban(int buid)`
* `int cmd(int uid, string cmd)`
* `int getNumClients()`
* `string getUserName(int uid)`
* `void setUserName(int uid, const string &in)`
* `string getUserAuth(int uid)`
* `int getUserAuthRaw(int uid)`
* `void setUserAuthRaw(int uid, int)`
* `int getUserColourNum(int uid)`
* `void setUserColourNum(int uid, int)`
* `void broadcastUserInfo(int)`
* `string getUserToken(int uid)`
* `string getUserVersion(int uid)`
* `string getUserIPAddress(int uid)`
* `string getServerTerrain()`
* `int getTime()`
* `int getStartTime()`
* `void setCallback(const string &in, const string &in, ?&in)`
* `void deleteCallback(const string &in, const string &in, ?&in)`
* `void throwException(const string &in)`
* `string get_version()`
* `string get_asVersion()`
* `string get_protocolVersion()`
* `uint get_maxClients()`
* `string get_serverName()`
* `string get_IPAddr()`
* `uint get_listenPort()`
* `int get_serverMode()`
* `string get_owner()`
* `string get_website()`
* `string get_ircServ()`
* `string get_voipServ()`
* `int rangeRandomInt(int, int)`
