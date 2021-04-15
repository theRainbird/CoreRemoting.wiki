### ServerConfig
Property|Description|Type|Default value if not specified
--------|-----------|----|------------------------------
HostName|Host name or IP address|string|"localhost"
NetworkPort|Network port to listen on|int|9090
MessageEncryption|Specifies if communication should be encrypted on message level|bool|true 
KeySize|key size for asymmetric encryption _(only relevant, if message encryption is enabled)_|int|4096
Serializer|Specifies the serializer to be used|ISerializerAdapter|new CoreRemoting.Serialization.Bson. BsonSerializerAdapter()
DependencyInjectionContainer|DI container used to resolve services|IDependencyInjectionContainer|new CoreRemoting.DependencyInjection. CastleWindsorDependencyInjectionContainer()
RegisterServicesAction|**Optional:** Action that is called on server startup, to register services in the DI container|Action<IDependencyInjectionContainer>|null
SessionRepository|Specifies a repository to hold sessions|ISessionRepository|new CoreRemoting.SessionRepository(...)
Channel|A channel to handle network communication|IServerChannel|new CoreRemoting.Channels.Websocket. WebsocketServerChannel()
AuthenticationProvider|**Optional:** A provider to handle authentification requests|IAuthenticationProvider|null
AuthenticationRequired|Specifies if authentification is required|bool|false
UniqueServerInstanceName|**Optional:** Unique name of the server instance _(Random name is used if not specified)_|string|_Guid generated at runtime_
InactiveSessionSweepInterval|Sweep interval for inactive sessions in seconds _(No session sweeping if set to 0)_|int|60
MaximumSessionInactivityTime|Maximum inactivity time in minutes before a session is swept|int|30
IsDefault|Specifies if this is the default server instance _(only relevant when using Classic Remoting API of CoreRemoting)|false

