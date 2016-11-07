# Design notebook entry

## Last week's critique
I agreed with Woky's comment about coming up with more definitive evaluation 
guidelines. Because I'm focused on language design and implementation, I haven't 
given much thought to the evaluation aspect yet. But it's definitely something I 
need to think more about once I have a working implementation. In addition, based 
on our discussion in class, I'll definitely need to allot more time in my project 
schedule for implementation. 

I also appreciated Woky's comment about considering how to present the coordinate 
system to the user in an intuitive way. Because I'm used the Java's coordinate 
system, I assumed it wouldn't be a big deal for the user. However, because other 
coordinate systems, such as ones used in mathematics, are different, I definitely 
should have some way of clarifying this to the users (who I'm assuming don't have 
any programming experience). This is something I'll consider more after language 
implementation.

## Description
Half of this week was spent on creating example animations in Processing. 
This was an important exercise for me to understand what the current limitations 
for line animations are. This provided motivation for my DSL and also helped 
inform some language design decisions. It was also just fun to learn some 
Processing! I ended up creating a cityscape animation (code can be found [here](Line-Animation-DSL/Processing Code Examples/cityscape_line_animation.java)). 

The other half of the week was spent on determining a host language and 
necessary tools for parsing. I ended up deciding on Java because Processing 
code could easily be converted to Java code and because there are seemingly 
good parser generators for Java. After a bit of research, I decided on using 
JavaCC as the parser generator, since there seems to be decent documentation 
and because it was recommended by several blogs and forums. However, I concern 
that I had with JavaCC (and parser generators in general) was being able to 
generate specific, user-friendly error messages. I tried to research this for 
a while but couldn't find much helpful information. All I really found were 
some tips on [Stackoverflow](http://stackoverflow.com/questions/36800025/how-to-create-specific-error-messages-based-on-parse-exceptions-in-javacc) and a site called [Lamba the Ultimate](http://lambda-the-ultimate.org/node/1018). 
It seems like I'll just need to dive in to working on the parser generators 
to really get an idea of how I'll be able to generate error messages, and I 
can also consult my peers and Prof. Ben.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

I wouldn't say it's an issue at this point, but the most pressing item on my 
agenda is beginning to work with my parser generator and figure out what kinds 
of limitations there will be. As I mentioned above, I'm uncertain about how to 
do error-handling, but I'm not exactly sure which questions yet because I haven't 
attempted it yet.

**What questions do you have for your critique partners? How can they best help
you?**

I may have already asked my critique partners, but I'd like to ask if they have 
any experience with parser generators (ideally with Java) and see if they have 
any particularly good resources for learning how to use them or if they can address 
my concerns about error-handling.

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

I spent around 8 hours on the project this week, but I felt like most of the time 
was spent looking at documentation and scouring forums. It feels like a slow moving 
process at this point so I hope I can get some more tangible outputs for this upcoming 
week!