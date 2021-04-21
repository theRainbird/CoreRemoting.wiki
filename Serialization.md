Objects cannot be sent over the network as they are. They need to be serialized into a byte array in order to be transferred. 
After received, the byte array must be deserialized into an object again.
CoreRemoting does all this serialization work for you automatically.

To make our life more exciting, there are different ways to serialize C# objects. And each of these different ways has advantages and disadvantages. The serializers, that implement that different ways of serialization, are not hard coded into CoreRemoting. Serializers are integrated via an adapter component instead. Such an adapter must implement the [ISerializerAdapter](https://github.com/theRainbird/CoreRemoting/wiki/API-Reference#iserializeradapter) interface.

CoreRemoting supports the following serializers out of the box: 
Serializer|Description|Serializer adapter class
----------|-----------|------------------------
BSON _(with JSON.NET)_|Serializes almost every type into a [Binary JSON](http://bsonspec.org/) stream|[BsonSerializerAdapter](https://github.com/theRainbird/CoreRemoting/wiki/API-Reference#bsonserializeradapter)
BinaryFormatter|Serializes types that are marked [[Serializable]](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute?view=netframework-4.8) or implement [ISerializable](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.iserializable?view=netframework-4.8) interface into a byte stream|[BinarySerializerAdapter](https://github.com/theRainbird/CoreRemoting/wiki/API-Reference#binaryserializeradapter)

 