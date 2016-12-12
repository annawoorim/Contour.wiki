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

# Language Design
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
I used Scala along with the core Processing library. Initially, I had planned to used Java as the host 
language, since it is the host language of Processing, along with a Java parser generator. I knew I wanted to 
use Processing from the beginning because it made it provided an existing framework for creating animations, 
rather than having to create them completely from scratch. At first, it seemed like the only options for 
writing Processing code outside of the Processing IDE was in Java or Python. However, after some searching 
on the web, I discovered a way to import the Processing library into Scala. 

Even though Scala is still a pretty new language for me, I had become somewhat familiar with the parser 
combinators. Because using Scala's parser combinators would allow the language to be much more easily 
extensible over using a Java parser generator, I decided to use Scala as the main host language. In 
particular, it was important for me to use a language that would allow for the implementation of data 
structures, and this seemed to be quite difficult using a parser generator. Although the data structure 
implementation is still in progress, I'm glad I decided to use Scala because I know it can be used to 
eventually implement data structures and other more complex features.

### External DSL 
Contour is an external DSL. This was important to me because I really wanted Contour to be accessible 
to those who had never programmed before, and an internal DSL would undoubtedly be more intimidating to 
first time programmers. Users can write a Contour program in a simple text file, which most people have 
created and worked with before. However, it is a bit complicated at first to learn how to run Contour 
programs in Terminal. Therefore, in a future version of the language, I'd like to create a nice IDE, 
similar to the Processing IDE, that allows the user to run the program using a simple GUI interface.

### Architecture
The most important component of the language architecture is the middle, which is the part that 
translates the user's Contour programs into a Scala program that can be run as a Java application. 
Contour programs are parsed into a list of rules in an Intermediate Representation. Then, these rules 
are transferred into Scala code and called in a Scala class with predefined methods from the core Processing 
library. Finally, the Scala code is compiled into Java bytecode, which is then executed as Java application 
which displays the resulting animation.

#### Parsing
The [Parser](https://github.com/annawoorim/Contour/blob/master/Contour/src/main/scala/contour/Parser.scala) essentially takes in a Contour program as a string and converts it into a list of different 
"rules". Rules can define a property of the line, a property of the background, the start coordinate of a line, 
or, most importantly, the next direction the line will extend into. The first three types of rules are called in 
reverse order, meaning that if there are conflicting properties or start coordinates, the latest ones written in 
the code will be reflected in the animation. However, for the last type of rule, which determines the next direction 
the line will move in and how far it will move, rules will be called in the order they are written. 

#### Intermediate Representation
The [Intermediate Representation](https://github.com/annawoorim/Contour/blob/master/Contour/src/main/scala/contour/RulesIR.scala), or IR, allows a contour program to be represented in Scala. 
In order to construct the IR, I made several case classes for the different types of rules which extended 
the superclass, RulesIR. This allowed methods to be invoked on different types of rules, which was important 
because each step of an animation required information on all of the different types of rules. However, it was 
important to separate represent different types of rules as different case classes because it allowed the code 
to be much more readable and modifiable.

#### Execution
In order to implement the state machine for generating animations, I had to figure out a way to convert 
Contour code into imperative statements in Scala. This proved to be the most difficult part of the 
implementation process because there were so many ways to write the same animation in Scala. However, I was 
quite restrained by having to eventually call the bulk of the Scala code into the [draw() method] (https://processing.org/reference/draw_.html) from the 
Processing library. The code in the draw() method continually executes in a loop until the program is stopped. 
This method is where the animation magic happens. However, because of its continual execution, it was hard 
to keep track of several different rules that were only supposed to be called once. 

At first, I translated Contour direction rules (i.e. rules like Right, Left, Up, Down) into a series of 
if-else statements in the draw() method. However, this ended up becoming too complicated too quickly, and 
it was difficult to make sure all of the else statements were being called when they were supposed to. In 
addition, there was no way of creating "stand-alone" else statements, since a statement cannot begin with 
"else" in Scala. This ended up being a semantic barrier for translating Contour code into Scala code.

Therefore, I had to come up with a different technique for generating statements, and I ended up with a 
technique that involved two arrays, one that kept track of the number of coordinates a line moved during 
the execution of a rule, and one that determined whether or not the next rule should be executed. Using this 
information, I was able to generate a single if statement for each rule. These if statements are then called 
in the draw() method, which allows for the animation to happen.

Whereas in Contour, the user can simply tell a line to extend in different directions, in Scala, it is 
necessary to keep track of the position of the line at all time and to make sure the end point of the 
line is updated correctly. Rules in Contour make it easier to understand how a line is being modified, 
whereas in Scala, it is necessary to keep track of the current coordinates of the line at all times, since 
changing the coordinates is what causes the line to appear animated.

# Evaluation

## DSL-yness
Contour is very domain specific! Even within the domain of animations, Contour is unique in that it focuses 
solely on line animations. It is quite far from a general purpose language, as the syntax is very limited 
and the output is unique.

## What worked
I'm really happy with how my language is so simple yet allows for the creation of endlessly complex 
animations. I would say that many of the example animations I made are on the simpler end, so I'd love 
to see the sorts of animations that others could make. I'm also happy that I was able to add customizable 
properties like line thickness and color because even small changes like these lead to so many more 
possibilities.

## What could be improved
Given more time, I really wish I was able to implement better error-checking. Right now, the error-checking 
is very minimal, and I could see how a user (especially one that hasn't programmed before) could easily become 
perplexed when a long and undecipherable error message comes up. I hope to work on addressing syntax errors more 
effectively as well as implementing semantic error checks as well (i.e. to check whether a line is out of boundary).

I also think my parser could be more concise. In a rush to finalize the language, I admittedly ignored some 
good coding practices and have quite a few repeated lines of code that could be condensed into a single method. 
I also might create a different superclass for the line and background properties, as this information is not 
needed for the animation of the line and it would be more clear to separate different kinds of rules.

I am also determined to eventually implement a RuleList data structure mentioned in the language design 
section. This is a really important feature that would allow the user to have a much more productive experience, 
as they wouldn't need to tediously repeat lines of code. I spent quite a bit of time trying to implement this 
feature, but had trouble figuring out how to parse and save a RuleList. 

Down the line, I'd like to implement a feature that allows multiple lines to be animated at once. This 
would allow cool mirroring and repeated animation effects and more complex animations in general!

Finally, a distant goal I have is to create an IDE for Contour that makes running animations more seamless.

## Evaluation methods
The most important tool I used for evaluating my language was simply having my peers use it. In particular, 
I tested Contour with people ranging from having extensive programming experience to not having any prior 
programming experience.

From testing Contour with some of my DSL classmates as well as receiving feedback from my critique partners, 
I was able to make minor modifications to the syntax that made the language much more cohesive, such as 
changing all the rules to a parenthesis format (i.e. Right(10), Color(blue), Size(500,500), etc.). I was 
also given feedback to clarify the coordinate system that the lines follow, which spurred me to create the 
[diagram](https://github.com/annawoorim/Contour/raw/master/Resources/contour_coordinate_system.png?raw=true) in the documentation.

From testing Contour with my friends without programming experience, I learned that it was necessary to 
really clarify the process of running animations on the command line as well as installing the language 
itself. Therefore, I ended up creating a (hopefully) comprehensive [guide](https://github.com/annawoorim/Contour/wiki/Contour-Guide) that non-CS folks could easily 
understand!

## Difficulties
As I mentioned in the previous section on Execution, I initially had a bit of trouble figuring out the 
best representation for each animation rule. Writing rules for line animations is incredibly tedious in 
Processing/Scala, but there were a couple different ways of writing them. It took a while to figure out a 
representation that my DSL could be parsed into.

It also took some work to figure out how to separate some of the code into different methods. In particular, 
because the draw() method is called for every frame, I had to make sure not to unnecessarily put code in this 
method and make the program less efficient.

A feature I continue to have trouble with is implementing the RuleList data structure that I mentioned 
throughout this writeup. For some reason, I wasn't able to find super clear documentation on Scala's parser 
combinators, and therefore, I had trouble figuring out seemingly simple things such as parsing lines into 
strings and numbers. I am still open to suggestions on documentation on parser combinators!

Finally, I had some trouble getting my program to run on the command line with sbt. There were a few different 
files I had to configure to get sbt to work with Contour, and it was only after a few hours of looking at sbt 
documentation and responses on Stack Overflow that I was finally able to get animations running with sbt!