# Language design and implementation overview

## Language design
###How does a user write programs in your language (e.g., do they type in commands, use a visual/graphical tool, speak, etc.)?
The user creates a text file that defines a set of rules and properties for a line 
animation. In order to view the resulting animation, the user compiles and runs the 
text file. The result is a Java applet that displays the animation.

Ideally, there would be simple GUI with a half section where the user could write their 
code the other half section where the user could see the resulting animation from their 
code (similar to ContextFree). However, for the sake of making quicker progress, I plan 
to leave this as a reach goal until I have a robust, working language.

###What is the basic computation that your language performs (i.e., what is the computational model)?
This domain corresponds with a data interpretation model, since the user is basically 
defining a set of rules results in the corresponding 2D line animation. More specifically, 
it can also be seen as state interpretation because the user is defining the state of a 
line or multiple lines and where they should travel next. When the program runs, the rules 
will be read in line by line and the appropriate line animations will be displayed.

###What are the basic data structures in your DSL, if any? How does the user create and manipulate data?
At the moment, the only data structure in my DSL is a "RuleList". A RuleList allows the 
user to store a set of rules so that repeated rules can be called more concisely. For 
example, if a user wanted to create a simple square animation, they could define a 
RuleList such as:
```
RuleList square =
{
	Right: 10
	Down: 10
	Left: 10
	Up: 10
}
```

Now, the user can invoke this RuleList multiple times to create multiple square 
animations at different locations:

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

Start(20,40)
Draw square

Start(20,60)
Draw square

Start(20,80)
Draw square
```

###What are the basic control structures in your DSL, if any? How does the user specify or manipulate control flow?
For the first iteration of language implementation, I don't plan to have any control 
structures. However, a feature I might add to a later implementation is allowing the 
user to more easily write repeating animations. This would be done with a "Repeat" 
statement, which contains a parameter for how many times the body of the method should 
be executed. The "Add" method, which is invoked inside of the repeat method, defines 
how much the x- or y-coordinate should be incremented or decremented. For example, the 
previous could be rewritten as:

```
RuleList square =
{
	Right: 10
	Down: 10
	Left: 10
	Up: 10
}

Repeat(4)
{
	Start(20,20)
	Draw square
	Add(0,20)
}
```

###What kind(s) of input does a program in your DSL require? What kind(s) of output does a program produce?
The program requires at least one line (which is created through with a "Start" value) 
and at least one rule for this line. This would be the most basic input, but more complex 
inputs might be a program with multiple lines, multiple rules, RuleList's, and modified 
line properties. 

The output of the program is a Java applet that displays the resulting line animation. 
Ideally, there would be an option to export this animation so that it could be embedded 
in web pages.

###Error handling: How can programs go wrong, and how does your language communicate those errors to the user?
One kind of error that would inevitably occur is a syntax error. For example, if a 
user forgot to add a bracket around a set of rules for a RuleList, the user should be 
notified with an error message that says something like "Bracket missing". In addition, 
if the user forgets a colon in a rule (i.e. Right: 10), then there should be an error 
message that says "Colon missing". It would be great if these errors could refer to 
specific line numbers in the text file, but I'm not sure how feasible this is. 

A more major, semantic error that could occur is if the user forgot to define a Start 
value for a line. The program should then notify the user with a message like "Please 
define Start value". In addition, if the user has not defined any rules, then they 
should be notified with "Please define a rule". Another error could arise if a user 
defines a Start value or rule that results in a line becoming out of bounds, in which 
case they should be notified with a message like "Line becomes out of bounds!" I imagine 
in this case the program should still be able to compile and run, but once the line 
becomes out of bounds the user is notified. However, for all of the other errors, the 
program should not run. 

###What tool support (e.g., error-checking, development environments) does your project provide?
My DSL provides error-checking at compile time, and hopefully the errors will reference 
specific line numbers (if applicable). In addition, a reach goal is for my program to 
have a nice GUI where the user can write their code on one side, press a "Run" button, 
and see their line animation on the other side. This would allow the user to test their 
code more efficiently. 

###Are there any other DSLs for this domain? If so, what are they, and how does your language compare to these other languages?
As I mentioned in previous write-ups, [Processing](https://processing.org/) is a DSL that 
is similar to the type of language I want to create. It is a language for "learning how to 
code within the context of the visual arts", and it allows the user to create still digital 
art as well as animated digital art. I would say that Processing is a much more general 
purpose language within the domain of animation compared to my language, which only supports 
a specific kind of animation - 2D line animation. There are many libraries that extend the 
language, and Processing libraries can also be imported into general purpose languages such 
as Java and Python. In addition, Processing seems to use many established programming 
paradigms, so the language might be unintuitive for those who have never programmed before. 
As a result, I think Processing requires a greater investment of time to learn, so it may not 
be as immediately accessible as my language.

The [CSS3 Animations](http://www.w3schools.com/css/css3_animations.asp) library “allows animations of most HTML elements.” It is less expressive than Processing in the sense that it can only be used to create really 
basic animations or animate existing elements. I think a drawback of this is that it also 
requires knowledge of HTML and may be intimidating for people without programming experience. 
Because the sole purpose of HTML/CSS isn't for animations, it may be confusing for new users 
to see non-animation features when they're only interested in the animation capabilities of 
the language. Thus, I think my language would be a little easier to learn and requires less 
sifting through obscure documentation.

Finally, there is a feature in Powerpoint that allows for [line animations](https://www.screenr.com/6Rg), and if we’re playing the “Is this a DSL?” game, I definitely think this would count as a DSL. Animations in 
powerpoint are really simple to use, and they allow people without programming knowledge to add 
animations in their presentations. I could see how it would be initially easier for new users to 
learn animations in Powerpoint over my language, but with more complex animations, Powerpoint 
would entail a much more tedious process than my language. In addition, the animation scope of 
Powerpoint is significantly more limited for line animations, so ultimately my DSL might be 
preferable even for those without prior programming experience.

## Example computations
In this very basic example, an animated 10-by-10 pixel square is created. The line begins at 
coordinate (50,50) - this coordinate system is the same one that Java uses, in which the 
origin is in the upper left corner. 
```
Start(50, 50)
Right: 10
Down: 10
Left: 10
Up: 10
```

In this example, a RuleList is created that defines a set of rules for creating an animation 
of a spiral. The properties of the first line is defined: speed, weight, color, and disappearance 
(whether or not the line will disappear as it's moving). The first line is created by defining 
the Start value, and the animation begins with the statement "Draw spiral". Another spiral is 
created with this same set of rules but with slightly different properties. The properties 
remain the same as they are initially defined, unless they are redefined (i.e. for the second 
spiral, only the Color property is redefined). 

```
RuleList spiral = 
{
	Right: 10
	Down: 10
	Left: 15
	Up: 15
	Right: 20
	Down: 20
	Left: 25
	Up: 25
}

Speed(20)
Weight(50)
Color(red)
Disappearance(true)

Start(50, 50)
Draw spiral

Color(blue)
	
Start(100, 50)
Draw spiral
```

## Language implementation
Because I wanted my language to look as non-"code-like" as possible, I decided to go with 
an external implementation. I think many features of my language could be implemented as 
an internal DSL, but because of how I want RuleList's to be defined and the possibility 
for nesting RuleList's, it is necessary to implement my language as an external DSL. 

I decided on Java as my host language because it is a language that is reasonably decent 
with animations, though I've realized that animations in any general purpose programming 
language are pretty tedious. I initially created sample programmings with Processing and 
considered using it as my host language, but Processing code can be exported as Java code. 
Therefore, I decided it'd be a good idea to use Java, especially because there are 
verifiably decent parser generators for Java that are relatively well-documented. Also, 
I feel pretty comfortable with Java, and even though I am unfamiliar with parser generators, 
I think it would be better to learn how to use parser generators rather than to painstakingly 
learn how to render animations in a more DSL-friendly language like Scala. Based on what 
I've read online, it seems like [JavaCC](https://javacc.java.net/) is one of the most reliable parser 
generators for Java. I plan on learning how to use JavaCC in the next few days so that I can 
begin to make progress on my language implementation.

So as a high-level overview of my language, the text file of code written by the user will 
be parsed into Java code (the parser is generated by JavaCC). The Java code will then be 
executed as a Java applet that will display the 2D line animation created by the user.

Since I had a pretty specific syntax design from the get go of my project, I haven't made 
any significant syntax changes yet. However, I imagine that once I begin to implement my 
language, I'll be forced to make some compromises (can attest from my experience with Picobot).