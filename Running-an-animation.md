In order to run an animation, open your computer's [command line](https://www.davidbaumgold.com/tutorials/command-line/).

In the command line, navigate to the "Contour" directory. 
An easy way to do this is to type `cd `, drag the Contour folder into the command line, then hit enter
(see this [demonstration](https://github.com/annawoorim/Contour/blob/master/Resources/contour_directory_navigation.gif?raw=true)).

Then, type in the following:
```
sbt "run-main contour.LineAnimation folder/filename.txt"
```
**folder** should be replaced with the name of the folder the animation is in.  
**filename.txt** should be replaced with the name of your animation text file.

For example, try pasting in the following:
```
sbt "run-main contour.LineAnimation example_animations/simple_square.txt"
```
A simple square animation should begin running!
