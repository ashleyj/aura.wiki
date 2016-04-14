# Frequently Asked Questions 

### How do I pass options to my applications, similar to '-D' in java?
 Each binary has built in support for a special argument `-rvm:`. To pass arguments, such as `-Dos.name`, to your binary, use the following format: `-rvm:Dos.name="test"`

###Which OS are supported
* FreeBSD (64 bit)
* Linux (32 & 64 bit)
* OS X (32 & 64 bit)

###What are the limitations of Aura
Aura, like RoboVM and any other method of AOT compiling java bytecode, does not support any form of bytecode manipulation. Common libraries and frameworks that do bytecode manipulation include:
* javassist
* powermock

###What does Aura provide over RoboVM and other forks
The RoboVM project was started to create cross-platform mobile applications in Java. Aura was forked at the time RoboVM changed to a closed source model. The idea behind forking RoboVM was to take the solid base the RoboVM team had created and focus it more at desktop/server. The mobile-specific code has been (mostly) removed, along with iOS bindings and obj-c core.

Aura does not support 
* line number stacktraces 
* [JDWP](https://docs.oracle.com/javase/1.5.0/docs/guide/jpda/jdwp-spec.html) interface
* JavaFX 

###How can I help?
* Fork
* Submit Issues
* Correct what needs correcting --  mistakes are made and things can 'always' be done better