# Design notebook entry

## Last week's critique

I did not yet receive a critique; however, based on discussions in class with 
my critique partners it was helpful to be able to test the syntax modifications 
and get feedback on how intuitive the syntax was. I was also able to test the 
added feature of diagonal lines with one of my classmates, who seemed to be able 
to pick up the syntax pretty quickly. I hope to test this feature this week with 
some folks without programming experience as well.

## Description

One of the biggest accomplishments since the last notebook entry is the added 
feature of diagonal lines. Now, users can define diagonal line animations using 
the following syntax (where x and y refer to how many x or y coordinates the line 
should move):

```
RightUp(x,y) or UpRight(y,x) 
LeftUp(x,y) or UpLeft
RightDown(x,y) or DownRight(y,x)
LeftDown(x,y) or DownLeft(y,x)
```

This is particularly exciting because it made it possible to animate the cityscape 
that I had initially programmed in Scala!

![Cityscape Image](https://github.com/annawoorim/Line-Animation-DSL/blob/master/Example%20Line%20Animations/animation%20pictures/cityscape.png?raw=true)

I also started working on implementing a feature that allows the user to save sets of 
rules. For example, if they wanted to save a diamond animation to call it multiple 
times they could save it as a "RuleList" called diamond:

```
RuleList diamond 
{
  UpRight(10,5)
  DownRight(10,5)
  DownLeft(10,5)
  UpLeft(10,5)
}
```

Then, to call this set of rules, the user would simply write: 

```
Draw diamond
```

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

Ideally, I'd really like to get the feature of saving sets of rules working. 
However, I've been having quite a bit of trouble figuring out how to parse this 
in Scala. I figure that it's definitely possible, but I think my remaining lack of 
knowledge on parser combinators is preventing me from figuring out how to implement 
this. I will definitely ask my critique partners as well as Prof. Ben if they could 
offer any advice on this.

In addition, I really need to do more error-testing and figure out a simple yet 
effective way of generating error messages. I've been putting this off for some time, 
but considering the project is due this Friday, I'll definitely devote the majority of 
my week to this.

**What questions do you have for your critique partners? How can they best help
you?**

If you have any advise on how to parse code between brackets and be able to somehow 
save this code, let me know! Or if you have any advice on how to parse and save 
variable-like elements in general!

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

I spent around 5 hours on the project this week. Unfortunately I've been quite busy 
with other projects, but I plan to devote the majority of this week to this project!
