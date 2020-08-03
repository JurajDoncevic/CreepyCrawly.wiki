![Arch model](https://github.com/JurajDoncevic/CreepyCrawly/blob/master/Wiki/CreepyCrawly_arch.png)

## Core
The core just holds the definition of an execution engine interface (IExecutionEngine).

## Language definition
The CrawlLang scripting language is defined here in an ANTLR4 grammar (.g4 file). This is also the place where ANTLR generated classes can be found (Listeners and visitors). These generated classes are then, according to need, extended and implemented later on.

## Output
An assortiment of singleton classes used for outputting command results.

## Language Engine
Basis of the CrawlLang execution functionalities. The command model is defined here. Each command type is defined as a class in the command model. Simple commands just have a functional reference to their possible concrete implementations. Complex commands (loops etc.) have multiple functional references for execution head, tail, iteration beginning and iteration end. The head and tail referenced methods should take care of the general context. Iteration referenced methods take care of the inner context for the complex command.

The ExecutionPlanListener is an extension of the ANTLR4 class and is used to set the execution plan according to the script code.

Here the execution plan is made by using an implemented ANTLR visitor to go through the script code. Also, execution method references are passed using the IExecutionEngine interface (hence the implemented execution engine is decoupled). 

The execution plan is also defined here. It consists of a list of commands from the command model- these commands hold the real runtime execution method references passed from IExecutionEngine.

## Selenium execution
Holds the complete implementation of an execution engine using Selenium. 

The SeleniumExecutionDriver is just a wrapper class around the Selenium Driver.

The SelenuimExecutionEngine implements the IExecutionEngine methods used in references by commands during execution (set in Language Engine).The SeleniumExecutionEngine also keeps track of current contexts and the execution stack.

This can be replaced by any other execution engine, if it implements the IExecutionEngine.
 