### ServerConfig
Property|Description|Type|Default value if not specified
--------|-----------|----|------------------------------
HostName|Host name or IP address|string|"localhost"
NetworkPort|Network port to listen on|int|9090
MessageEncryption|Specifies if communication should be encrypted on message level|bool|true 
KeySize|key size for asymmetric encryption _(only relevant, if message encryption is enabled)_|int|4096
Serializer|Specifies the serializer to be used|ISerializerAdapter|new CoreRemoting.Serialization.Bson. BsonSerializerAdapter()
DependencyInjectionContainer|DI container used to resolve services|IDependencyInjectionContainer|new CoreRemoting.DependencyInjection. CastleWindsorDependencyInjectionContainer()
RegisterServicesAction|Action that is called on server startup, to register services in the DI container|Action<IDependencyInjectionContainer>|null
SessionRepository|Specifies a repository to hold sessions|ISessionRepository|new CoreRemoting.SessionRepository(...)
Channel|A channel to handle network communication|IServerChannel|new CoreRemoting.Channels.Websocket. WebsocketServerChannel()