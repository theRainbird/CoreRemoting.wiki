## What about HTTPS?
Currently there is no SSL/TLS implementation that works with .NET Framework 4.x and .NET Core/.NET 5+ and also running on Windows and Linux the same way. So CoreRemoting don't support HTTPS out of the box. Instead of encrypting on transport layer, CoreRemoting has integrated support to encryption on message layer.<br>
Please see next section for details.

If you cannot live without HTTPS, then you can implement custom CoreRemoting communication channels.
Implement [IServerChannel](https://github.com/theRainbird/CoreRemoting/wiki/API-Reference#iserverchannel) and [IClientChannel](https://github.com/theRainbird/CoreRemoting/wiki/API-Reference#iclientchannel) to accomplish this _(Have a look at [Configuration](https://github.com/theRainbird/CoreRemoting/wiki/Configuration) to find out how you can tell CoreRemoting to use your custom channels)_.

## Message Encryption
If message encryption is enabled _(default setting)_, the serialized [messages](https://github.com/theRainbird/CoreRemoting/wiki/API-Reference#wiremessage) are signed and encrypted, before sent over the network.<br>

**RSA** is used for asymmetric encryption, signing and secure key exchange.<br>
**AES** is used for symmetric encryption of the message data.

No certificate files are needed. CoreRemoting uses the BCL Cryto APIs directly.

Message encryption configuration must be set the same on server and client _(e.g. if server has message encryption on and client has not, the client will not be able to establish a connection)_. The same goes for key size. Both client and server create their own key public/private key pair. The keys must have the same key size _(default is 4096)_.

## Authentication



