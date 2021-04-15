### ServerConfig
Property|Description|Type|Default value
--------|-----------|----|------------------------------
HostName|Host name or IP address|string|"localhost"
NetworkPort|Network port to listen on|int|9090
Message Encryption|Specifies if communication should be encrypted on message level|bool|true 
KeySize|key size for asymmetric encryption _(only relevant, if message encryption is enabled)_|int|4096
Serializer|Specifies the serializer to be used|ISerializerAdapter|BsonSerializerAdapter
Dependency InjectionContainer|DI container used to resolve services|IDependency InjectionContainer|CastleWindsorDependency InjectionContainer
Register ServicesAction|**Optional:** Action that is called on server startup, to register services in the DI container|Action<IDependencyInjectionContainer>|null
SessionRepository|Specifies a repository to hold sessions|ISessionRepository|SessionRepository
Channel|A channel to handle network communication|IServerChannel|WebsocketServerChannel
AuthenticationProvider|**Optional:** A provider to handle authentification requests|IAuthenticationProvider|null
AuthenticationRequired|Specifies if authentification is required|bool|false
UniqueServer InstanceName|**Optional:** Unique name of the server instance|string|_Guid generated at runtime_
InactiveSession SweepInterval|Sweep interval for inactive sessions in seconds _(No session sweeping if set to 0)_|int|60
MaximumSession InactivityTime|Maximum inactivity time in minutes before a session is swept|int|30
IsDefault|Specifies if this is the default server instance _(only relevant when using Classic Remoting API of CoreRemoting)|bool|false

