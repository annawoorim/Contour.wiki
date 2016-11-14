# Design notebook entry

## Last week's critique
I have not received a written critique yet. However, following conversations 
with my critique partners last week, I significantly changed my implementation 
plan. I had initially planned to implement my DSL using a Java parser generator. 
However, I was hesitant about this because of the limitations of both my ability 
to use a parser generator as well as the features of the parser generator itself. 
I also tried searching for parser combinators for Java, but I couldn't find many. 
The ones that I did find didn't seem to be well-documented. My critique partners 
then suggested that there might be a way to use Scala to parse my DSL but to have 
the output code be in a different language, such as Java. 

I ruminated on this idea and went back to Scala to see if it would be possible 
to implement my DSL with a combination of Scala and Java. However, after some 
heavy digging on the internet I found out that the Processing library could be 
imported into Scala! This was a game changer because now I could write the 
animations in Scala and also be able to parse my DSL using Scala.

TL;DR I'm implementing my language in Scala now.

## Description
I spent about a third of my time this week rewriting (sample animations)[www.google.com] in 
Scala using the Processing library. This was somewhat of a challenge in itself 
because I realized I'm still a noob when it comes to Scala. However, this was 
an important exercise for me because I realized how freaking tedious it is to 
do continuous line animations in Scala/Processing. Hence, there's definitely 
a need for my DSL! 

Also, after a process of trial and error as well as sifting through probably 
all the documentation that exists for this domain, I realized that there are 
a handful of different ways that animations can be programmed. 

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
