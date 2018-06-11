# The Development Environment

## The Story of Microsemi
A few years ago, I started at Microsemi. My job was to work on an atomic-clock. They gave me a blank hard-drive and desktop computer without a cover and without hard drive. I put it together, installed Ubuntu, installed Mercurial, and then went to build.

### Makefiles on top of makefiles
Like many build systems, this one was an organized set of makefiles. The root makefile would invoke makefiles in subdirectories. This powerful setup is daunting to developers joining a project. [Some kind of GUI tool, that works with existing makefiles, would be helpful.]

It took me two weeks to get a reasonable code-build-test iteration going. Everyone was impressed with how quickly I got up to speed.

All said, the biggest issue was the lack of a debugger.

### No Debugger
Development slows down without a debugger. Much more thought has to go into programming. Debugging becomes difficult. Code quality goes down. It's baffling that there are projects and professionals that don't use debuggers.

In my own projects, I always use a debugger. I step through every line of code I write. I test my assumptions. I inspect variables. This always improves my code.

I don't litter my code with print statements where I think I will need them at compile time only to wish I had added a different print statement.

Using print statements requires you know how things work. When you are unsure how things are working, print statements are no substitute for single stepping through code, watching and learning how the program is actually running.

### Greatness of Integrated Debugging
Debuggers also provide an incredible set of additional, and growing tools such as memory-breakpoints, counted-breakpoints, and now backtracing.

Changing variable values. Jumping the program-counter.

Debuggers and IDEs with the ability to modify code, compile, and continue are life-chaning.

## Professional Tools
see Herb Brooks: Cobbler's Children Have No Shoes.
