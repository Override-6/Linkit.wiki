## First of all
The Wiki is currently being drafted, as long as the Linkit Project becomes mature. 
Don't be disturbed by some "//TODO", the (small) size of some categories or even illogical sentences.

# What is Linkit ?
Linkit is a Scala framework that is designed to make the development of connected systems as easy and autonomous as possible. The framework generates a Network system, that can handle multi connection, packet serialisation, configurable packet creation and injection, "Network Objects", Synchronized Objects (The [GNOM](https://drive.google.com/file/d/1nbuscC1mLd_I047VNW8X0u1uEzGGsiVZ/view?usp=sharing)), resources management, class and script generation, even an adapted threading system has been created. Those features / systems have been created and designed in order to make the user not aware of the network management, to only take care about what to do, instead of how to do it.
## How is it "Autonomous"? 
Linkit's goal is to satisfy the user's needs by making sure that he writes as little code as possible. For example, the serialization system allows to send any object (it uses "Unsafe" methods, but this is configurable, so that it uses safer methods, which in return makes the serialization less removable), or the creation of connected objects, called "Synchronized objects" is done for any object without the user having to write code to make an object suitable for synchronization (it is however necessary to ensure that the class of the object is extensible).

## If Linkit is too autonomous, maybe it is complicated for the user to do specific things?
Well no, because everything is configurable. You can define your own rules and each class is designed to be extensible. Moreover, the scripting system makes the configuration dynamic, combinable and easily "storable" in dedicated resource files. For synchronized objects (a great feature of this framework) a language, which supports the integration of Scala code (soberly called the "behavior" (or ".bhv") language) has been developed in order to be able to precisely keep the control of these objects and describe their behavior.

# Features
## Connection Features
* Multiple connection per application.
* Synchronized/Shared cache : 
   - Extendable and easy to use shared cache system.
   - Simple shared caches             : Shared Collection, Shared Map, Shared Instances
   - More complex and powerful caches : Synchronized objects, (like CORBA) but more powerful because any kind of object (see specification) can be synchronized without writing any piece of code.
     However, the synchronised objects' behaviors can be controlled using Behavior descriptors and ".bhv" files. (see wiki for more).
* Static RMI. basic feature but can be very powerful if combined with synchronized objects.
* Packet management, (registrable channels, Multithreaded packet injection, extendable system)
* Customizable / Configurable packet persistence.

## Local Features
Most of local features are a non negligeable help for writing and maintaining your network developement.  
* Resource handling (Attach a representation for a Folder or a File, Access to resources of a distant machine, checksums).  
* ForkJoinPool-like thread system + Using Scala Futures for thread tasks.  
* Simple Class Source generation (using ClassBlueprints) and language Compilator management in order to quickly create classes at runtime.  
* ClassMapping (Mainly used for Packet Persistence) Simply assignates a class name to its name hashcode code.  
* Script creation. Write your code in a file and then use it for configuration, simple execution, performing remote code execution... 


# Requirements
* Linkit needs a modern Java version to execute (Java > 11) 
* Linkit needs an access to Unsafe
   * Used for Serialisation, synchronized objects allocation, and by Reactor in order to run faster.
* Linkit must have an access to the file system in order to cache needed resources
   * Generated classes used for object synchronization, scripting and ".bhv" language code integration are stored in a folder in order to avoid the class generators to compile classes each time.

# Architecture Overview
## Modules
The architecture of the Linkit Framework is actually simple :
You have the API, that contains all the abstraction, then the Engine Module, that implements the API and abstracts a part of the connection management for the Server and Clients modules.
## Application
As for the modules, you have the ApplicationContext interface defined in the API, then the LinkitApplication, which is an abstract class that defines most of the Engine's code, and finally the ServerApplication and ClientApplication that handles the connections
   