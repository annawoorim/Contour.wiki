# Start
Every animation must have a Start(x,y), which specifies the x- and y-coordinate
where the line begins.
This is the (x,y) coordinate system that Contour uses:

<img src="https://github.com/annawoorim/Contour/blob/master/Resources/contour_coordinate_system.png?raw=true" alt="Contour Coordinate System" width= "300"/>

# Rules
A series of rules define the path of the line. These rules can be:
```
// Perpendicular Lines
Right(n) // n is the number of pixels the line will be extended
Down(n)
Left(n)
Up(n)

// Diagonal Lines
RightDown(n) or DownRight(n)
RightUp(n) or UpRight(n)
LeftDown(n) or DownLeft(n)
LeftUp(n) or UpLeft(n)
```

# Properties
The following properties of the line and background can be customized:
```
// Line Properties
Color(color) // red, orange, yellow, green, blue, purple, black, white, or grey
Width(width) // small, medium, or large
Speed(speed) // slow, medium, or fast

// Background properties
Background(color) // red, orange, yellow, green, blue, purple, black, white, or grey
Size(x,y) // x is the width in pixels, y is the height in pixels
```  

The default values for these properties are: 
```
// Line Properties
Color(white)
Width(medium) 
Speed(medium) 

// Background properties
Background(black)
Size(500,500)
```

# Comments
Use // to comment:
```
// This is a comment!
```


# Example Programs
Confused? Uninspired? Check out these [sample programs](https://github.com/annawoorim/Contour/tree/master/Contour/example_animations) to get a sense of how to write a Contour program.  