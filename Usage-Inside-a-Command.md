Once you have the mod in your development environment, you can begin using it.
* To create a new BrigOpts command, you need to create a class that extends ExpectingCommand, the base class for all BrigadierOpts commands.
* For the constructor, it needs to take in a vanilla CommandDispatcher<CommandSource> like a normal command.
* You need to define the abstract methods that define the command permission level, command name, command arguments (map of ArgumentNames to WrappedArgumentTypes), and command branches (map between ArgumentNames and ArgumentBranches, by default this is defined as all ArgumentNames being mapped to the DEFAULT branch).
* The other abstract method you need to implement is called `execute(CommandSource commandSource, Map<ArgumentName, Object> arguments)`
* This method defines the functionality of the command. You get the CommandSource as well as a map between all of your ArgumentNames and actual argument values. Arguments not passed in by the user will not be in this map, so you can use the presence of an ArgumentName to see if the value is actually there before you try to get it. The Objects inside of the map should be able to be safely cast to the output class of your appropriate ArgumentType<>.

***

# ArgumentNames and you

ArgumentName is a class added by BrigadierOpts, used in logic for parsing arguments. ArgumentName consists of several different pieces of information, such as the name of the argument, whether or not the argument is required (all possible outcomes will have required arguments defined first), and whether it is literal (important for defining different "branches" of the command, and are always considered required).

***

# Branches? This isn't a tree!

ArgumentBranches are a way of automatically generating different branching "paths" of the command, based off of the literals. Branches cannot extend off of non-literal arguments. As mentioned before, Branches are defined using a non-abstract method which, by default, just sets all of the ArgumentNames' branches to the default branch, ArgumentBranch.DEFAULT. You do not have to override this method unless you absolutely need to.

***

# Wrapping things up!

WrappedArgumentType is a class used for abstracting calls to all vanilla and Forge ArgumentTypes. You shouldn't have to extend this class, but the main method, getArguments is what is most important should you do so. To create one (you literally need to create them) you need to provide an ArgumentType to wrap inside of the constructor.