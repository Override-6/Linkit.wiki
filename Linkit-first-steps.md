# Let's start Linkit
First of all, let's remember that Linkit have two implementations of the Engine (Client and Server), For all examples and explanations, we will use the Server Engine. But keep in mind that it's exactly the same for the Client Engine.

## Application Configuration
So, let's start Linkit ! For that we need an ApplicationConfiguration, that we can build using the ServerApplicationConfigBuilder. The applicatoon configuration defines all parameters and stuff that will be used during the app configuration.  
//TODO dress the list of all configuration parameters.

```scala
//Replace "Server" with "Client" for Client launch.
val config           = new ServerApplicationConfigBuilder {
            override val resourceFolder: String = resourcesFolder
        }
```
You may be intriguated by the lack of option. Dont worry: if you don't override an option, the default one will be used. Here, the used configuration only overrides the most important option (which MUST be defined by the user): the `resourceFolder`. If you took a look at Linkit's requirements, you may be aware that Linkit needs a resource folder in which it can store all the resources it generates. to do that, Linkit needs a resource folder in which all generated classes, scripts, sources etc will be stored.

## Launch the application then Open a connection.
Once you get your `config` object, you'll need to call the static method `launch` of the application you want to launch. (ServerApplication for the Server Engine, and ClientApplication for the Client Engine)

```scala
val serverApp = ServerApplication.launch(config, getClass)
```
 ### « But, what is the "getClass" argument ? »
Well, When the Application launches, it's gonna do a Class mapping over all the jdk's classes (following an internal class filter). This mapping has been created for serialisation, in order to make packets 60% shorter than they could be if classes would be defined by their names instead of a mapped identifier. In fact, the second argument of the `launch` method is a  vararg. All the given classes' jar location will be used by the ClassMapping in order to map the entire library they are contained. This means that only one class of each used library may be given, including the current program that uses the LinkitFramework. For example, if you want to send packets containg a GSON's library object, you must also put any class contained in the GSON library.

### Okay, now let's create a connection 
Because the ApplicationContext trait does not defines method that allows you to handle connection (as it's an implementation stuff), you'll have to do it by using the methods that comes from its implementation.
Once you have your application, you can use the methods defined in the ServerApplication in order to open a connection (`openServerConnection`), for ClientApplication, it is `openClientConnection`.

## Connection Configuration
As for the Application, a Connection must be opened from a ConnectionConfiguration.
### List of the configurable values for ConnectionConfigurations
//TODO
We will create the minimal required ServerConnectionConfiguration in order to open a ServerConnection.
```scala
val serverConfig = new ServerConnectionConfigBuilder {
                    override val identifier: String = "Server1"
                    override val port      : Int    = 48484
}
```
Then, simply do
```scala
serverApp.openServerConnection(serverConfig)
```
You can open an unlimited number of connection, if you want to retrieve a connection from its string identifier or its port number, you can use ApplicationContext#getConnection

### Using Schematics
Well, we have created our first application and opened one connection, but we could do this using less code. Schematics are a parameter defined in the ApplicationConfiguration Builders that allows you to define multiple  connections configuration.  
Here is an example: 

```scala
val config           = new ServerApplicationConfigBuilder {
            override val resourceFolder: String = resourcesFolder
            loadSchematic = new ScalaServerAppSchematic {
                servers += new ServerConnectionConfigBuilder {
                    override val identifier: String = "Server1"
                    override val port      : Int    = 48484
                }
                server += //you can define another connection
            }
        }
val serverApp = ServerApplication.launch(config, getClass)
val server1 = serverApp.getConnecion("Server1")
```
