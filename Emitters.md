# Emitters guide

Kokolib creates proxies and handlers with dynamic types and methods that are emitted with il when the mod is being loaded, when a method is being generated with il Kokolib uses ```ModHandlerEmitter``` objects to know how to read the parameters that will be passed to a method from the received packet , and vice versa, use an emitter to know how to write an instance of an object to a packet.

KokoLib includes some emitters by default, for primitive types and for common tmod classes, however if you are using the library and would like to be able to use a type of your own in a handler then you can create your own emitters.

## Creating an Emitter

To create an emitter you just have to inherit the ```ModHandlerEmitter<T>``` class and implement the Read and Write methods, the generic type T must be the type to which we are adding support

Example emitter for Vector2:
```csharp
class Vector2Emitter : ModHandlerEmitter<Vector2>
{
	public override Vector2 Read(BinaryReader reader)
	{
		return new(reader.ReadSingle(), reader.ReadSingle());
	}

	public override void Write(BinaryWriter writer, Vector2 ins)
	{
		writer.Write(ins.X);
		writer.Write(ins.Y);
	}
}
```
The ```Read``` method is used when you receive a packet and the ```Write``` method is when you are going to send it, remember that you must read things in the same order that you write them.
Once this is done, you will be able to use the Vector2 type as a parameter of your handlers.

### Notes
You can also create emitters by emitting the il code directly, see the [PrimitiveEmitters](https://github.com/Tabizzz/KokoLib/blob/master/Emitters/PrimitiveEmitters.cs) file for reference.