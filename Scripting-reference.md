RoR server supports scripting in [AngelScript](https://www.angelcode.com/angelscript/) language. You can run them via config file or command line arguments, see [README](https://github.com/RigsOfRods/ror-server/blob/master/README.md) and [documentation](https://github.com/RigsOfRods/docs.rigsofrods.org/blob/gh-pages/gameplay/multiplayer-server-setup.md)

This document describes server script API.

# Terminology

* **UID** ~ User ID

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

