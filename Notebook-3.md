# Design notebook entry

## Last week's critique
One minor but effective change I made based on the critique was having the 
direction rules (Right, Left, Up, Down) be written as Right(50) rather than 
Right:50. I definitely think this was a good call, and it's made my language 
look more uniform and minimal.

A piece of feedback that I've received in my critique as well as user testing 
was clarifying that the origin (0,0) is in the upper left corner of the animation 
frame. I haven't yet clarified this in my instructions, but I plan on adding this 
by my next language iteration.

Finally, I've added comments to most of my code now and made it a lot more readable!

## Description

I completed the first iteration of my DSL implementation this week. I finished 
the [intermediate representation](https://github.com/annawoorim/Line-Animation-DSL/blob/master/LineAnimate/src/main/scala/lineAnimate/RulesIR.scala) early this week and then finished the [parser 
implementation](https://github.com/annawoorim/Line-Animation-DSL/blob/master/LineAnimate/src/main/scala/lineAnimate/Parser.scala). I ran some tests to make sure both the intermediate representation 
and the parser was working correctly, though I plan to go back and test this 
more rigorously. 

The biggest challenge this week was getting my program to run from the command 
line. It took some effort to familiarize myself with sbt and get my program 
configured correctly. I tried to mimic the piconot implementation, but ran into 
some issues since I needed to configure my program within both the Scala and 
Processing framework. In particular, I spent a lot of time reading through 
documentation about PApplet, which is a special type of Java program used as the 
window for Processing. 

Ultimately, I got the programs to run from the command line! Sample animations from 
user testing can be found [here](https://github.com/annawoorim/Line-Animation-DSL/tree/master/LineAnimate/resources).



**TODO:** Fill in this part with information about your work this week:
important design decisions, changes to previous decisions, open questions,
exciting milestones, preliminary results, etc. Feel free to include images
(e.g., a sketch of the design or a screenshot of a running program), links to
code, and any other resources that you think will help clearly convey your
design process.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**


**What questions do you have for your critique partners? How can they best help
you?**

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
