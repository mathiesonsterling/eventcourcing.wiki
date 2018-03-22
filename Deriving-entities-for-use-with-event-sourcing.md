Basic concepts  . . . .
* You MUST provide an empty constructor for your entity.  This is a function of how .NET generics work, and allows the library to create the entity at will.  Possible future enhancements will allow a Load function of the Repository to sidestep this and allow proper DI.

*Only one handler of an event type is allowed per entity.