# Welcome to the KokoLib wiki!

KokoLib's aims to facilitate the writing of common and repetitive net code.

## Why use this

With this you will no longer have to write each parameter in a mod packet and then have to read it again on the other side, you will not have to worry about assigning id to the packets or anything like that, you just have to create a handler and invoke its methods, easy!

## Creating a handler

To create a handler you must create an interface that will contain the methods that you can call from the clients on the server, let's take this interface as an example:
```cs
public interface INpcMover
{
    void Move(int who, float x, float y);
}
```
Keep in mind that in an interface you can have more than one method, and that you can have several interfaces that you will use to create handlers.

The next thing you should do is create a class that inherits from ```ModHandler<T>```, "T" should be the type of the interface we created previously, like this:
```cs
internal class NpcMover : ModHandler<INpcMover>, INpcMover
{
    public override INpcMover Handler => this;
	
    public void Move(int who, float x, float y)
    {
    }
}
```
```ModHandler<T>``` requires that you override the Handler property, this property must return an instance that is actually used to execute the code, in this example we are creating our own handler by inheriting our interface to have everything in one, that's right more easy!

### Making and sending a packet

Sending a packet to our handler is easy, we just have to call the method from our clients through the ```Net<T>``` class:
```cs
Net<INpcMover>.Proxy.Move(0, 12f, 30f);
```
The Proxy property returns an instance of type T, INpcMove in our case, so all the methods defined in our interface can be invoked through Proxy in a strongly typed way and what is actually happening is that we are executing that method in the other side, if you call it on a client it will be executed on the server, if you call it on the server it will be executed on all clients and if you call it on SinglePlayer it will be executed directly.
See that you no longer have to get a ModPacket and manually write each parameter!

### Receiving packets

Receiving a packet is done! The implementation we created above is the one used to receive a packet, so you don't need to read anything from a BinaryReader since you are receiving the parameters directly in the method.

Let's create a body in our implementation to make it clearer how to work:
```cs
public void Move(int who, float x, float y)
{
	if(Main.netMode == NetmodeID.Server || Main.netMode == NetmodeID.SinglePlayer)
	{
		Main.npc[who].position = new Vector2(x, y);
	}
	else
	{
		Net<INpcMover>.Proxy.Move(who, x, y);
	}
}
```
Our implementation will move the npc if we are on the server or singleplayer, if we are on a client then we run it on the server.

## Full Code

Here is all the code you can use as an example to create Handlers:
```cs
public interface INpcMover
{
	void Move(int who, float x, float y);
}
internal class NpcMover : ModHandler<INpcMover>, INpcMover
{
	public override INpcMover Handler => this;

	public void Move(int who, float x, float y)
	{
		if (Main.netMode == NetmodeID.Server || Main.netMode == NetmodeID.SinglePlayer)
		{
			Main.npc[who].position = new Vector2(x, y);
		}
		else
		{
			Net<INpcMover>.Proxy.Move(who, x, y);
		}
	}
}
```

## Supported types
You cannot use any type as a parameter of a handler, it must be a supported type, you can see the [supported types here](https://github.com/Tabizzz/KokoLib/tree/master/Emitters) or add support for your own types by seeing the [Emitters guide](https://github.com/Tabizzz/KokoLib/wiki/Emitters).

## Notes
The library is under development and I plan to implement some features such as being able to mark a handler so that it only runs on the server, preventing its execution on clients.