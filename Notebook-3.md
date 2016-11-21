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

Ultimately, I got the programs to run from the command line! I had a friend try 
writing programs in the language and was able to get some helpful feedback (described 
in more detail in the [milestone](https://github.com/annawoorim/Line-Animation-DSL/wiki/Preliminary-evaluation)). Sample animations from user testing can be found [here](https://github.com/annawoorim/Line-Animation-DSL/tree/master/LineAnimate/resources).

_Still image of a spiral animation. It would be nice to figure out how to embed the 
animated version!_
![spiral](https://github.com/annawoorim/Line-Animation-DSL/blob/master/Example%20Line%20Animations/animation%20pictures/spiral.png?raw=true)

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

At this point, I am mostly looking to extend the language with a few more features 
that let's the user customize the animations more and reduce the amount of repeated 
code. However, one thing that I want to look more into and get advice on is how to 
implement a simple GUI through which a user could run their animations. Right now, 
the user has to run the program through the command line, which isn't very friendly 
for people without prior programming experience. If this is something that doesn't 
require too much implementation effort, I might consider prioritizing this before 
extending the language.

**What questions do you have for your critique partners? How can they best help
you?**

As I mentioned above, one question I have is how to go about implementing a GUI 
that the user could run programs with. If my critique partners have experience with 
this, I would love any advice! I'd like to know how much implementation effort this 
might require, so I can figure out if this is something I'd be able to complete before 
the end of the semester.

I'd also like to test my language again with my critique partners and receive more 
feedback on it!

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

I spent around 10 hours on the project this week - around 5 hours working on the 
intermediate representation and parser, and the other 5 hours configuring the 
program to run from the command line.