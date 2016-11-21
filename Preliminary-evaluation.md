### Describe what you've done to evaluate your design. Have you tried it out on potential                              users? If so, what did you ask the users to do?
After completing the first implementation of the language, I had someone test it out. I 
gave them brief set of [instructions](https://github.com/annawoorim/Line-Animation-DSL/blob/master/README.md) that described the syntax of the language
and how to run an animation. I asked them write a simple animation and to run the animation 
on the command line. The code for their animation can be found [here](https://github.com/annawoorim/Line-Animation-DSL/blob/master/LineAnimate/resources/experiment.txt). Since they had never 
used the command line before, they were a little confused on how to run the animation. Ideally, 
I'd like to create a nicer GUI that doesn't require the user to know how to use the command 
line. However, if this doesn't happen, I'll definitely need to make my instructions clearer, 
as my language is targeted towards those who have never coded before.

### What works well? What are you particularly pleased with?
Based on people's feedback, it seems like the syntax for my language is quite intuitive! I'm 
happy that I was able to implement the syntax, despite the many difficulties I ran into with 
updating the coordinates of the lines in the right order. I'm pleased that someone who has 
never coded before was able to easily pick up my language. That being said, the current 
language implementation is very bare bones, and I'm not sure how intuitive the language will 
be once I add in more features (i.e. storing sets of rules, allowing for multiple lines, etc.).

### What could be improved? For example, how could the user's experience be better? How                                 might your implementation be simpler or more cohesive?
One thing that I should definitely clarify is the sort of coordinate system that the animations 
are based on. The idea of the origin being in the upper left corner isn't intuitive, especially 
for folks who haven't programmed before. Creating a simple diagram of this coordinate system and 
including it in the instructions would definitely be helpful.

Another thing that came up during user testing was allowing for different screen sizes. Right now, 
I've set the default screen size as 500 by 500 pixels, but I plan to allow the user to customize 
this in the next iteration of my language. I also plan to allow the user to customize the line 
speed, line width, and background color.

Finally, I'm not satisfied with making my users have to run animations from the command line. I 
know this can be a really confusing and intimidating process for non-CS folks, so I'd love to be 
able to implement a simple GUI that allows the user to run their animation with the click of a 
button. However, my plan is to work on extending the language more before building a more user-
friendly GUI.

### Re-visit your evaluation plan from the beginning of the project. Which tools have you                                used to evaluate the quality of your design? What have you learned from these evaluations?                               Have you made any significant changes as a result of these tools, the critiques, or user tests?
One tool I used was simply testing my language with some of my peers. Many people I've shown my 
language to are people with a background in programming. However, I'm looking forward to testing 
my language with more people without programming experience. It was really exciting to have my 
friend, who hasn't programmed before, create something in my language. Although they had a positive 
response to the experience, I definitely realized that I need to better clarify the coordinate 
system for the animations as well as the steps for running the animations via the command line. 

A small change that I made as a result of critiques was having all rules be followed by parentheses. 
Initially, I had it so that start would be called as Start(x,y) and the different animation directions 
be called as something like Right: 50. However, my critique partners suggested it might be better just 
to call it as Right(50). Though it was a small change, it definitely helped my language look and feel 
more uniform.

One thing I haven't had the chance to do is rigorous testing and error-checking. Since I was in a rush 
to have a completed language implementation, I didn't get around to handling syntax and semantic errors. 
This is something I plan to work on a lot over the next week.

### Where did you run into trouble and why? For example, did you come up with some syntax                                that you found difficult to implement, given your host language choice? Did you want                                      to support multiple features, but you had trouble getting them to play well together?
I initially had a bit of trouble figuring out the best representation for each animation 
rule. Writing rules for line animations is incredibly tedious in Processing/Scala, but 
there were a couple different ways of writing them. It took a while to figure out a 
representation that my DSL could be parsed into. 

It also took some work to figure out how to separate some of the code into different methods. 
In particular, because the draw() method is called for every frame, I had to make sure not 
to unnecessarily put code in this method and make the program less efficient.

Finally, I had some trouble getting my program to run on the command line with sbt. Because 
I had to stick with the Processing framework within Scala, I was limited in how I could modify 
some of the methods in my main [LineAnimation class](https://github.com/annawoorim/Line-Animation-DSL/blob/master/LineAnimate/src/main/scala/lineAnimate/LineAnimation.scala).

### What's left to accomplish before the end of the project?
I'm aiming to implement the following features before the semester ends (in order of highest to 
lowest priority):
* Saving rule sets (allowing the user to store a set of rules as a variable, and being able to call                      this rule set more than once
* Customizable features (line color/width/speed, background color)
* Diagonal lines (in a way that isn't super tedious for the user)
* Multiple animations (more than one line animating at a time)
* Running animations from GUI rather than command line (need to talk more with Prof. Ben about this,                          if this is more feasible than I think it will be a higher priority)