![Arch model](https://github.com/JurajDoncevic/CreepyCrawly/blob/master/Wiki/CreepyCrawly_arch.png)

## Core
The core just holds the definition of an execution engine interface (IExecutionEngine).

## Language definition
The CrawlLang scripting language is defined here in an ANTLR4 grammar (.g4 file). This is also the place where ANTLR generated classes can be found (Listeners and visitors). These generated classes are then, according to need, extended and implemented later on.

## Output
An assortiment of singleton classes used for outputting command results.

## Language Engine
Basis of the CrawlLang execution functionalities. The command model is defined here. Each command type is defined as a class in the command model. Simple commands just have a functional reference to their possible concrete implementations. Complex commands (loops etc.) have multiple functional references for execution head, tail, iteration beginning and iteration end. The head and tail referenced methods should take care of the general context. Iteration referenced methods take care of the inner context for the complex command.

 