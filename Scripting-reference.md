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

`curlStatusType` ~ Used by `curlStatus()` callback, see descriptions below for meaning of arguments.
* `CURL_STATUS_INVALID` ~ Should never be reported.
* `CURL_STATUS_START` ~ New CURL request started, n1/n2 both 0.
* `CURL_STATUS_PROGRESS` ~ Download in progress, n1 = bytes downloaded, n2 = total bytes.
* `CURL_STATUS_SUCCESS` ~ CURL request finished, n1 = CURL return code, n2 = HTTP result code, message = received payload.
* `CURL_STATUS_FAILURE ~ CURL request finished, n1 = CURL return code, n2 = HTTP result code, message = CURL error string.

# Classes

`ServerScriptClass` ~ main interface with the server, available as global variable `server`, see above.
* `void Log(const string &in)`
* `void say(const string &in, int uid, int type)`
* `void kick(int kuid, const string &in)`
* `void ban(int buid, const string &in)`
* `bool unban(int buid)`
* `int cmd(int uid, string cmd)` ~ Execute AngelScript code on the client, see `RoRnet::MSG2_GAME_CMD`
* `int getNumClients()`
* `string getUserName(int uid)`
* `void setUserName(int uid, const string &in)`
* `string getUserAuth(int uid)` ~ Returns one of { 'admin', 'moderator', 'ranked', 'bot', 'none' }
* `int getUserAuthRaw(int uid)` ~ Returns value of `authType` enum, see above.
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
* `void setCallback(const string &in func_role, const string &in func_name, ?&in func)` ~ Registers a callback function. The function prototype depends on the role argument:
    * 'frameStep' ~ `void fn(float)`
    * 'playerChat' ~ `int fn(int, const string &in)`
    * 'gameCmd' ~ `void fn(int, const string &in)`
    * 'playerAdded' ~ `void fn(int)`
    * 'playerDeleted' ~ `void fn(int, int)`
    * 'streamAdded' ~ `int fn(int, RoRnet::StreamRegister@)`
    * 'curlStatus' ~ `curlStatus(curlStatusType, int, int, string, string)` ~ Provides progress and result info, see `server.curlRequestAsync()`
* `void deleteCallback(const string &in, const string &in, ?&in)`
* `void throwException(const string &in)` ~ Raises an error in the scripting engine, see [asIScriptContext::SetException()](https://www.angelcode.com/angelscript/sdk/docs/manual/classas_i_script_context.html#a6f0f071215e0f7effc0b765043f01275)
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
* `void curlRequestAsync(string url, string displayname)` ~ Launches CURL on background, see callback 'curlStatus' and enum `curlStatusType`.
