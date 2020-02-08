# Backend

Note that the x and y positions in the backend are different from the frontend. The backend uses relational fractions, and the frontend uses coordinates. See "toCoordinates()" and "fromCoordinates()" in the DrawSpace class for information on how positions are translated from the frontend to backend and vice-versa.

## PollyObject  
public abstract class **PollyObject**  

A PollyObject applies to most objects in PollyPaint that can be displayed, such as shapes, lines, and the DrawSpace  

### PollyObject()  
*Description*: A constructor that creates a new PollyObject object  
*Parameters*: Float x (x position), float y (y position)  
*Returns*: A PollyObject object  

### setPosition()  
*Description*: Sets the PollyObject's x and y coordinates    
*Parameters*: float x (x position), float y (y position)  
*Returns*: Void  

### setRotation()
*Description*: Sets the degrees the PollyObject is rotated  
*Parameters*: float r (degrees to rotate object)  
*Returns*: Void  

### getPosition  
*Description*: Returns x and y coordinates of the PollyObject, in that order  
*Parameters*: None  
*Returns*: float[]  

### getRotation()
*Description*: Returns number of degrees a PollyObject is rotated  
*Parameters*: None  
*Returns*: int  

### display()   
*Description*: Displays a PollyObject on the canvas
*Parameters*: float[] pos | The first float is the x position, the second the y position  
*Returns*: Void   

## ColorfulObject
public abstract class **ColorfulObject** extends **PollyObject**  

An PollyObject that has border and/or fill color

### ColorfulObject()
*Description*: A constructor that creates a new ColorfulObject  
*Parameters*: float x (x position), float y (y position) | Sets the x and y positions in Superclass  
*Returns*: A ColorfulObject   

### setBorderColor()
*Description*: Sets the color of the object's border  
*Parameters*: int r (red value), int g (green value), int b (blue value)  
*Returns*: Void  

### setFillColor()   
*Description*: Sets the inner color of the object, not including the border    
*Parameters*: int r (red value), int g (green value), int b (blue value)  
*Returns*: Void  

### int[] getBorderColor()
*Description*: Returns an int array with values that make up the border color. Position 0 is the red value, position 1 is the green value, and position 3 is the blue value.   
*Parameters*: None  
*Returns*: int[]  

### int[] getFillColor()
*Description*: Returns an int array with values that make up the fill color. Position 0 is the red value, position 1 is the green value, and position 3 is the blue value.   
*Parameters*: None  
*Returns*: int[]  

## Group  
public class **group** extends **PollyObject**  

### Group()  
*Description*: A constructor that creates a new Group object.  
*Parameters*:  float x (x position), float y (y position) | Sets the x and y positions in Superclass 
*Returns*: A Group object  

### addMembers
*Description*: Adds objects to the group  
*Parameters*: ArrayList<Object> prospectives  
*Returns*: Void  

### getMembers
*Description*: Returns a list of all the objects in the group  
*Parameters*: None  
*Returns*:  ArrayList<Object> 

### setPosition
*Description*: Sets the position of the group
*Parameters*: float x (x position), float y (y position)  
*Returns*: Void  
**Note**: This functionality might move to a different part of the code.

## DrawSpace
public class **DrawSpace** extends **ColorfulObject**  

The DrawSpace represents the section of the canvas that the user draws on. It also includes all the objects the user draws.  

### DrawSpace()  
*Description*: A constructor that creates a new DrawSpace object  
*Parameters*: Float x, float y, float w, float h  
*Returns*: A DrawSpace object  

### setRotation()  
*Description*: Sets the degrees the PollyObject is rotated  
*Parameters*: int r (degrees to rotate the object)  
*Returns*: Void  

## getAllObjects()  
*Description*: Gets a list of all other objects in the DrawSpace.  
*Parameters*: None  
*Returns*: ArrayList<PollyObject>  

### getObjectAt()
*Description*: Returns the object at the same location as the mouse.   
*Parameters*: float mouseX (mouse x position), float mouseY (mouse y position)  
*Returns*: Void  

### toCoordinates()
*Description*: Translates from relational fractions (used on the backend) to coordinates (used on the frontend)  
*Parameters*: float[] pos | The first float is the x position, the second the y position  
*Returns*: float[] | The first float is the x position, the second the y position  

### fromCoordinates()
*Description*: Translates from coordinates (used on the frontend) to relational fractions (used on the backend) for a location where the mouse is    
*Parameters*: float mouseX (mouse x position), float mouseY (mouse y position)  
*Returns*: float[]  | The first float is the x position, the second the y position  

## display()  
*Description*: Displays the DrawSpace and all the objects present on it. It calls the individual display function of each object in the DrawSpace.  
*Parameters*: None  
*Returns*: Void  

# Questions
- Is r for rotation in degrees?