# Design notebook entry

![Scala Meme](https://i.imgflip.com/12llwx.jpg)

Basically how I felt this week.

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

### Writing example programs in Scala
I spent about a third of my time this week rewriting [sample animations](https://github.com/annawoorim/Line-Animation-DSL/tree/master/Example%20Line%20Animations/src) in 
Scala using the Processing library. This was somewhat of a challenge in itself 
because I realized I'm still a noob when it comes to Scala. However, this was 
an important exercise for me because I realized how freaking tedious it is to 
do continuous line animations in Scala/Processing. Hence, there's definitely 
a need for my DSL! 

Also, after a process of trial and error as well as sifting through probably 
all the documentation that exists for this domain, I realized that there are 
a handful of different ways that animations can be programmed. Initially, I 
used a series of conditional (if-else) statements for animating the line. 
However, I ran into problems with this as I was implementing an internal 
representation for my DSL, so I went back and experimented with different 
ways of representing this same information. For a while, I tried different 
variations of pattern-matching, but ultimately I went back to using 
conditional statements. However, in this case, I exclusively used "if" 
statements (and no "else" statements). I'll explain why this ended up being 
necessary in the next section!

### Implementing the language
I didn't think the language implementation process would be as slow-moving as 
it was this week. But I think this speaks to the relative lack of documentation 
of my domain and, subsequently, the real use that my language could have. At 
this point, I feel like it'll be valuable not only to share my language with the 
community but also to compile my experiences and create documentation on the 
different ways to animate a continuous line in Processing (turns out there are a 
lot of horrifically tedious ways - but it's possible nonetheless!).

My biggest effort this week was in trying to create an internal representation for 
my DSL. The main problem that I ran into is outlined below.
* I had initially written "rules" in Scala for animating a line in the following 
manner:
```
    var x, y: Float = 200
    point(x,y)

    if(x<300 && y==200) 
      x+=1 
    else if(x==300 && y<300) 
      y+=1
    else if(x>200 && y==300) 
      x-=1
    else if(x==200 && y>220) 
      y-=1
```
* However, I couldn't think of a reasonable way for a rule in my DSL to be 
parsed into an "else if" statement, since "else" isn't a valid start of a line 
in Scala.
* I then tried writing rules using pattern-matching:
```
    var x, y: Float = 200
    point(x,y)

    (x,y) match {
    case a if (x<300 && y==200) => x+=1
    case b if (x==300 && y<300) => y+=1
    case c if(x>200 && y==300) => x-=1
    case d if(x==200 && y>220) => y-=1
    }
```
* This was probably better Scala form anyways, but it didn't solve my problem. 
I still wouldn't be able to parse a rule written in my DSL into individual case 
statements because, again, "case" isn't a valid start of a line in Scala.
* At this point, I was wondering if there was any easy solution for this that I 
just wasn't aware of due to my inexperience with Scala. A harder solution that 
I considered was basically implementing my own control-flow structure (i.e. 
creating my own if/else methods) and converting my rules using this. However, 
before trying this, I decide to brainstorm a little more about a different way 
I could write "rules" in Scala.
* Then, I realized I could animate a line exclusively using if statements!
```
    var x, y: Float = 200
    point(x,y);
    
    if(rule1<100 && start1) {
      x+=1
      rule1+=1
    }
    if(rule1 == 100) 
       start2 = true
       
    if(rule2<100 && start2) {
      y+=1
      rule2+=1 
    }
    if(rule2 == 100)
        start3 = true
        
    if(rule3<100 && start3) {
      x-=1
      rule3+=1
    }
    if(rule3 == 100)
        start4 = true
        
    if(rule4<80 && start4) {
      y-=1
      rule4+=1
    }
    if(rule4 == 80)
        start5 = true
```
* This is by far the clunkiest way to implement line animations in Scala, but 
it happened to be the best representation that my DSL could be parsed into. Now, 
each rule written in my DSL could validly be parsed into two "if" statements in 
scala. 
* I'm still in the progress of using this implementation in my intermediate 
representation for my DSL, but I'm hoping to complete the first iteration of 
language implementation before Wednesday's class.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

As described above, my biggest issue was with finding an ideal way of writing rules 
for animation in Scala, and being able to parse rules written in my DSL into these 
Scala rules. I'm hoping I solved this issue, but I'm still in the process of finishing 
my intermediate representation.

**What questions do you have for your critique partners? How can they best help
you?**

I didn't really spend any time on re-evaluating my language syntax this week, since 
I was so caught up in trying to get an implementation done. So I'd like to go over 
my proposed syntax with my critique partners and see what they think!

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

I spent around 12 hours on the project this week. I'd say around 4 hours was spent 
on writings sample animations in Scala, 8 hours was spent on language implementation 
(mostly trying to find a solution to the issue mentioned above).