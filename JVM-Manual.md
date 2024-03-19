# Home

Welcome to the JVM manual.
Here you will find many core Java reverse engineering concepts.

# In the off chance you're a beginner and learning from this
We suggest you start at the descriptors page then go to the instruction set, control flow and then you can pick whatever you want to learn about.


***

# Invocation types

When you invoke methods in Java, the instructions get compiled to four(*) types of instructions.

*: There is `invokedynamic`, but it isnt directly related to usual method calling and is quite the beast to explain.

The main instructions for invoking methods are `invokestatic`, `invokevirtual`, `invokeinterface` and `invokespecial`. Each of these basically do the same thing with some minor differences and restrictions.


## `invokestatic`	

Invokes a static method which you have access to. For this to work, you need to provide:

Owner class name
* Method name
* Method descriptor (for disambiguation against other methods with the same name)
* Method invocation will fail if the method is either not static, not accessible or the owner class couldn't be loaded.

All arguments in the method descriptor will be popped from the stack IN REVERSE, so the arguments are to be provided in order.