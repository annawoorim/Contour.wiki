# Project description

## Motivation
This DSL allows those who don't have prior coding or animation experience to be
able to create line animations. Animation is typically a very tedious process,
and digital animation often requires knowledge of multiple platforms to create
images or forms and then to animate them. In general, animation requires a
significant investment of time to learn, which prevents people who may have a 
casual interest from learning animation.

A DSL is a nice tool for the users because it allows them to create a potentially 
complex and interesting output (2D animations) using a small set of expressions. 
It also allows the user to quickly modify the animations they created by simply 
modifying a line of code. Though animations can be done in a variety of ways, a 
DSL seems like one of the most accessible animation tools, especially since this 
DSL will be comprised of simple words/phrases and numbers. Additionally, my DSL 
deals with a more limited domain of line animations using a 2D coordinate system, 
and it will be interesting to see the creative animations that people can make 
within the constraints of this domain. 

## Language domain
My DSL addresses the domain of 2D animation and, more generally, digital art. 
This domain is not only useful for professional artists but also for anyone who
wants a medium for creative expression. It is a domain in which people can express 
stories and ideas in novel and meaningful ways. Anyone who might have an interest
in animation or digital art will benefit from this language. In addition, people 
who want to learn how to code but might be intimidated by the idea can benefit from
this DSL. I could definitely see my DSL being used as an educational tool to 
introduce people to programming in a really fun way!

[Processing](https://processing.org/) is a DSL that is similar to the type of language I want to create. 
It is a language for "learning how to code within the context of the visual arts", 
and it allows the user to create still digital art as well as animated digital art. 
There are many libraries that extend the language, showing its extensibility and 
success as a readable and writable language. I actually think this DSL addresses the 
desire to create art and animation very effectively, and I wish I had known more 
about this before! I plan to explore what sorts of animations have been created in 
Processing to determine what sorts of animations might be possible in my DSL. I 
suppose a drawback of the language is that it has such a wide range of features that 
it might require some investment of time to become proficient with the language, and 
it is not necessarily the most intuitive for those who have never programmed before.

The [CSS3 Animations](http://www.w3schools.com/css/css3_animations.asp) library “allows animations of most HTML elements.” It is less expressive than Processing in the sense that it can only be used to create 
really basic animations or animate existing elements. I think a drawback of this is 
that it also requires knowledge of HTML and may be intimidating for people without 
programming experience. However, the syntax is pretty readable and I could see how I 
can use elements of it in my own DSL.

Finally, there is a feature in Powerpoint that allows for [line animations](https://www.screenr.com/6Rg), and if we’re playing the “Is this a DSL?” game, I definitely think this would count as a DSL. 
Animations in powerpoint are really simple to use, and they allow people without 
programming knowledge to add animations in their presentations. This is an example 
of a 2D line animation that was created in Powerpoint!

## Language design
My DSL has an iterative design makes it easy for the user to understand exactly what 
they are outputting. A program in my DSL consists of a text file with sets of rules
that correspond to a certain animation sequence. The user should declare a start 
method before declaring a set of rules, which should be organized between curly 
brackets. When the program runs, the rules will be read in line by line and the 
appropriate line/rectangle objects will be created. A standalone Java application 
will pop up that shows the 2D animation produced by their rules. As the user is 
writing their code, they can intermittently run the program to have a sense of what 
their rules are producing. Ideally, the user will also have the option to export their 
animation as a video file. 

One semantic error that could occur is the line being out of boundary. In this case, the 
user should be notified with an error message that says, “Out of boundary!”. Additionally, 
the user may define the line with a speed that is too fast or weight that is to large, in 
which case they should be notified with a message like, “Invalid speed: must be between 1 
and 100”. The user may also forget to defining a starting coordinate and be notified with 
“Please define starting coordinate!”.