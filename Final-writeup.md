# Introduction
![Contour Logo](https://github.com/annawoorim/Contour/blob/master/Resources/animation_videos/contour_logo.gif?raw=true)  

Contour is  DSL for creating line animations. It was inspired by a desire to combine programming 
and digital art and to make this combination accessible for those without experience in either 
domains.

Animation is a field of digital art that I am quite interested in, but from my limited experience 
with digital animation, I have found it to be an incredibly tedious process. It requires a significant 
investment in time to learn how to use animation software, and often, knowledge of more than one 
platform is necessary to build an animation. It also takes time and creative energy to generate ideas 
for an animation. Thus, for those who may just have a casual interest in learning animation, the 
process may seem too arduous to learn.

Contour is a great language for beginners in animation and programming because it allows for the 
creation of a complex and interesting output with just a small set of commands. However, even 
seasoned animators and programmers may benefit from Contour because of its domain specificity since 
there are not many (if any) tools focused on line animation. Contour allows for quick generation of   
animations as well as quick modifications - all it takes is changing a short line of code! 

# Language Design Details
### Writing a program
The Contour Guide contains a [brief overview](https://github.com/annawoorim/Contour/wiki/Creating-your-first-animation) of how to write a program as well as more specific 
[documentation details](https://github.com/annawoorim/Contour/wiki/Contour-Documentation).  

The syntax of Contour is quite concise and intuitive. The only key words that users need to use are 
Start, Right, Left, Up, and Down. Though the syntax is quite minimal, the output can be quite complex 
and beautiful. This is nice for the user because it allows them to focus their efforts on planning and 
implementing their animations, rather than being caught up in learning a new syntax. The language does 
constrain users to one continuous line animation, but this constraint can lead to some creative results! 

Here's a daytime cityscape animation! The code for this animation can be found [here](https://github.com/annawoorim/Contour/blob/master/Contour/example_animations/day_cityscape.txt). 
 
<img src="https://github.com/annawoorim/Contour/blob/master/Resources/animation_videos/day_cityscape.gif?raw=true" alt="Day Cityscape" width= "400"/>

### Computational model
This domain corresponds with a data interpretation model, since the user is basically defining a set 
of rules which result in the corresponding line animation. More specifically, it can also be seen as state 
interpretation because the user is defines the starting state of a line and then defines where it should 
travel next (the next state). When the program runs, the rules are read in line by line and the resulting 
line animation is displayed in a Java application!

### Structures
In Contour, a form of control flow is the order in which the user declares rules (Right, Left, Up, Down, etc.). 
So for example, if a user writes a program like: 
```
Start(245,245)	
Right(10)	
Down(10)
Left(10)	
Up(10)		
```
After the Start coordinates are the declared, Right(10) executes first. It must complete execution before the 
the next rule, Down(10), is executed. When Down(10) is finished executing, then Left(10) will execute, and 
so forth.

At the moment, Contour does not support any data structures. However, I have been working on implementing 
a data structure called "RuleList", which would allow the user to store a set of rules so that repeating 
animations can be called more concisely. For example, if a user wanted to create a simple square animation, 
they could define a RuleList such as:
```
RuleList square =
{
	Right: 10
	Down: 10
	Left: 10
	Up: 10
}
```

Now, the user can invoke this RuleList multiple times to create multiple square animations:

```
RuleList square =
{
	Right: 10
	Down: 10
	Left: 10
	Up: 10
}

Start(20,20)
Draw square
Right(10)
Draw square
Right(10)
Draw square
Right(10)
Draw square
```

### Input/output
A Contour program requires the definition of a start coordinate (Start(x,y)) and at least one rule (Right, 
Left, Up, Down, RightUp, RightDown, etc.).

The output of the program is a Java app that displays the resulting line animation, like this Zig Zag! 

<img src="https://github.com/annawoorim/Contour/blob/master/Resources/animation_videos/zigzag.gif?raw=true" alt="Zig Zag" width= "400"/>

### Errors
Users are notified of all errors on the command line (where they run the animations). 

One kind of error that would inevitably occur is a syntax error. For example, if a user forgot to add a 
parenthesis at the end of a rule, like "Right(10", the user will be notified in the command line that a ")"  
was expected at that line. In addition, if the user writes a rule with an invalid parameter, such as 
"Right(hello)", then the user will be notified with "failure: invalid rule" for that line. The program will 
not run.

For property rules, such as Color and Speed, the user may type in an invalid parameter. For example, they 
could say Color(rad) instead of Color(red), in which case, they would be notified with "failure: invalid color" 
for that line. Another example is if they said Speed(slw) instead of Speed(slow), which should notify them with 
"failure: invalid speed". Again, in this case the program will not run.

However, if the user happens to define a start coordinate or rule that makes a line go out of bounds, then the 
program will still run, but no animation will appear.

### Tool support
Contour provides simple error-checking at compile time.

### Other line animation DSLs
[Processing](https://processing.org/) is a DSL that is a much more general purpose version of Contour. It is 
a language for "learning how to code within the context of the visual arts", and it allows the user to create 
still digital art as well as animated digital art. There are many libraries that extend the language, and 
Processing libraries can also be imported into general purpose languages such as Java and Python, which make 
it nice for those who already have experience in these languages. However, for those who have not programmed 
before, the language is likely unintuitive and a bit intimidating. Overall, Processing requires a greater 
investment of time to learn than Contour, so it may not be as immediately accessible as Contour. (However, 
Contour was actually written in Scala using the main Processing library, so shout out to Processing!)  

The [CSS3 Animations](http://www.w3schools.com/css/css3_animations.asp) library “allows animations of most HTML elements.” It is less expressive than Processing in 
the sense that it can only be used to create really basic animations or animate existing elements. I think a 
drawback of this is that it also requires knowledge of HTML and may be intimidating for people without 
programming experience. Because the sole purpose of HTML/CSS isn't for animations, it may be confusing for 
new users to see non-animation features when they're only interested in the animation capabilities of the 
language. Thus, I think Contour would  be a little easier to learn and requires less sifting through obscure 
documentation.

[Adobe After Effects](https://www.youtube.com/watch?v=KYWrw0D9HMw) allows for the creation of line animations, but the process is much more complicated than 
the output might suggest. It doesn't require coding, but it does require familiarity with the After Effect 
environment, which takes time to learn and is not quite as intuitive as Contour.

Finally, there is a feature in [Powerpoint](https://www.screenr.com/6Rg) that allows for line animations. Line animating in Powerpoint 
is actually a fairly simple process that allows people without programming or animation knowledge to add 
animations in their presentations. I could see how it would be initially easier for new users to learn 
animations in Powerpoint over Contour, but with more complex animations, Powerpoint would entail a much more 
tedious process than in Contour. 

# Example Programs
Animations written in Contour can be found [here](https://github.com/annawoorim/Contour/wiki/Example-Animations)!

# Language Implementation
### Host Language 

### Contour External DSL Architecture

#### Parsing
#### Intermediate Representation
#### Execution

# Evaluation

