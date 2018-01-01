# First steps in every project
1. Open your project where you want to implement CommandsAPI.
2. Go to your (gradle, maven, sbt or leiningen) configuration file. 
3. Add repository and dependency from [jitpack.io](https://jitpack.io/#sionzeecz/bukkit-commands-api)

## Lets start with a little code
1. Create class which extends **Command** from commandsapi package.
2. Override method `boolean onCommand(String[] args)`

This method is called **every time** when any type of `<sub>command` is called.  
Now we have command whats do our simple stuffs. Lets go register it in CommandsAPI

In your plugin's **onEnable** method add following line  
`CommandsAPI.INSTANCE.registerCommand("command", CLASS.class);`  
Where do you `command` replace with your command name and `CLASS` with your class what extends **Command**

And we are done. When you visit console a write `command` name, the command will be executed.

### More example code
1. Lets add a simple debug into your onCommand method. For example:  
`System.out.println("This is entrypoint for all subcommands.");`
2. Create method named `hello` what returns void and its first paramater will be String `text`.  
Add @SubCommand annotation for this method.
3. Add inside method: `System.out.println("Hello " + text + "!");`
4. Restart server and call `/command hello world`.

Output will be:
> This is entrypoint for all subcommands.  
> Hello World!

### How it works
It takes argument by argument and look up for:
* method which has @SubCommand and sends additional arguments to method parameters.
* class what implements **ICommand**, call its onCommand and continues in another argument search.

Example: /test b c d

```
Call onCommand of test with 'b', 'c', 'd'

IF EXECUTION IS NOT BREAKED - Look up if there is method 'b'
if yes -- execute that method with 'c', 'd'.
if no -- look up if there is class 'b'
    if yes -- execute onCommand with 'c', 'd'
    if EXECUTION IS NOT BREAKED - Look up if there is method 'c'
    if yes -- execute that method with 'd'
    if no -- ....... (recursively)
if there is no method or class 'b', call method 'onInvalidSubcommand('b', '/test b c d')'
if there is method with 2 parameters and is called with 3 arguments. Call method 'onInvalidParameters(method, args)' + vice versa
```