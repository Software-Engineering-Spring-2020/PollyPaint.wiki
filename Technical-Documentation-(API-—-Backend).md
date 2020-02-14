# Backend
# Main backend files

The only class accessible from the frontend is Window. All needed DrawSpace functionality is in this class. Other classes are protected and only accessible within the backend package.

Note that the x and y positions in the backend are different from the frontend. The backend uses relational fractions, and the frontend uses coordinates. See "translateCoordinates()" in the DrawSpace class for information on how positions are translated from the frontend to backend.

xo, yo, and basically any letter +o is represents translation or distance of change.

## ColorfulObject
protected abstract class **ColorfulObject** extends **PollyObject**  

An PollyObject that has border and/or fill color

### ColorfulObject()
*Description*: A constructor that creates a new ColorfulObject  
*Parameters*: sketch, float x (x position), float y (y position), int[] fillColor, int[] borderColor | Sets the sketch, x position, and y position in Superclass  
*Returns*: A ColorfulObject   

### setColor()
*Description*: Sets the color of the object's fill and border
*Parameters*: int r (red value), int g (green value), int b (blue value)  
*Returns*: void  

### setBorderColor()
*Description*: Sets the color of the object's border  
*Parameters*: int r (red value), int g (green value), int b (blue value)  
*Returns*: void  

### setFillColor()   
*Description*: Sets the inner color of the object, not including the border    
*Parameters*: int r (red value), int g (green value), int b (blue value)  
*Returns*: void  

### int[] getBorderColor()
*Description*: Returns an int array with values that make up the border color. Position 0 is the red value, position 1 is the green value, and position 3 is the blue value.   
*Parameters*: None  
*Returns*: int[]  

### getFillColor()
*Description*: Returns an int array with values that make up the fill color. Position 0 is the red value, position 1 is the green value, and position 3 is the blue value.   
*Parameters*: None  
*Returns*: int[]  

### setAlpha()   
*Description*: Sets the Alpha, or transparency, of the object
*Parameters*: float a
*Returns*: void

## DrawSpace
protected class **DrawSpace** extends **ColorfulObject**  

The DrawSpace represents the section of the canvas that the user draws on. It also includes all the objects the user draws.  

### DrawSpace()  
*Description*: A constructor that creates a new DrawSpace object  
*Parameters*: sketch, float x, float y, float w, float h  
*Returns*: A DrawSpace object  

## getAllObjects()  
*Description*: Gets a list of all objects in the DrawSpace.  
*Parameters*: None  
*Returns*: ArrayList<PollyObject>  

### getObjectAt()
*Description*: Returns the object at the same location as the mouse.   
*Parameters*: float mouseX (mouse x position), float mouseY (mouse y position)  
*Returns*: Void  

### getNumObjects()   
*Description*: Returns number of objects in the drawSpace.  
*Parameters*: None  
*Returns*: int  

### translateCoordinates()   
*Description*: Translates from relational fractions (used on the backend) to coordinates (used on the frontend)  
*Parameters*: float x, float y, float zoom  
*Returns*: float[] | The first float is the x position, the second the y position   

### relativePan()  
*Description*: Pans taking in account zoom factor  
*Parameters*: float xo, float yo, float zoom  
*Returns*: float[]

### pan()   
*Description*: Pans working off window coordinates  
*Parameters*: float x, float y
*Returns*: void

### setPosition() 
*Description*: Sets position of the DrawSpace  
*Parameters*: float x, float y  
*Returns*:  void

### display()  
*Description*: Displays the DrawSpace and all the objects present on it. It calls the individual display function of each object in the DrawSpace.  
*Parameters*: float zoom, boolean showGrid, float gridSpacing    
*Returns*: Void  

### addShape()  
*Description*: Add a shape to the DrawSpace. Returns boolean of if action was successful.  
*Parameters*: PollyObject shape  
*Returns*: boolean  

### indexOf()  
*Description*: Returns the index of a PollyObject from the list of objects in the DrawSpace  
*Parameters*: PollyObject shape  
*Returns*: int  

### getDimensions()  
*Description*: Returns four corners of the bounding box  
*Parameters*: None  
*Returns*: float[] | The first element is the pixelWidth, the second is the pixelHeight  
**Note: Has not been written yet / has purpose right now**

### displayGrid()   
*Description*: Displays grid over the DrawSpace  
*Parameters*: float spacing  
*Returns*: void

## Group  
protected class **group** extends **PollyObject**  

### Group()  
*Description*: A constructor that creates a new Group object.  
*Parameters*:  sketch, float x (x position), float y (y position) | Sets the x and y positions in Superclass 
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
*Returns*: void  
**Note**: This functionality might move to a different part of the code.

## PollyObject  
protected abstract class **PollyObject** extends **PShape**    

A PollyObject applies to most objects in PollyPaint that can be displayed, such as shapes, lines, and the DrawSpace  

### PollyObject()  
*Description*: A constructor that creates a new PollyObject object  
*Parameters*: sketch, float x (x position), float y (y position)  
*Returns*: A PollyObject object  

### getPosition  
*Description*: Returns x and y coordinates of the PollyObject, in that order  
*Parameters*: None  
*Returns*: float[]  

### setPosition()  
*Description*: Sets the PollyObject's x and y coordinates    
*Parameters*: float x (x position), float y (y position)  
*Returns*: void  

### setRelativeRotate()
*Description*: Increases PollyObject's rotates by a certain number of degrees     
*Parameters*: float r (degrees to add to rotation)  
*Returns*: void  

### getDimensions()   
*Description*:
*Parameters*:
*Returns*:

### withinScope()   
*Description*: Checks to see if coordinates are within bounding box of the object   
*Parameters*: float x, float y  
*Returns*: boolean

### display()   
*Description*: Displays a PollyObject on the DrawSpace
*Parameters*: none
*Returns*: void   

### pan()  
*Description*: Changes PollyObject's position by an x and y value   
*Parameters*: float xo, float yo  
*Returns*: void

### enlarge()  
*Description*: Enlarges PollyObject by a certain factor
*Parameters*: float factor   
*Returns*: void  

## Window
public class Window

### Window()   
*Description*: A constructor that creates a new Window object  
*Parameters*: sketch, float x (x position), float y (y position), float w (width), float h (height)
*Returns*: A Window object   

***DRAWSPACE RELATED FUNCTIONALITY***

### createDrawSpace()  
*Description*: Creates a new DrawSpace object  
*Parameters*: sketch, float x (x position), float y (y position), float w (width), float h (height)   
*Returns*: A DrawSpace object  

### zoom()   
*Description*: Draws the DrawSpace off-center once zoomed   
*Parameters*: float factor  
*Returns*: void  

### display()   
*Description*: Displays drawSpace  
*Parameters*: none
*Returns*: void    

### withinCanvas()  
*Description*: Determines if an x and y position is within the DrawSpace   
*Parameters*: float x, float y   
*Returns*: Boolean  

### canvasPan()  
*Description*: Pans the DrawSpace 
*Parameters*: float xo, float yo  
*Returns*: Void  

### reCenter()
*Description*: Re-centers the DrawSpace to its initial position  
*Parameters*: None  
*Returns*: Void  

### toggleGrid()   
*Description*: Toggles grid from "on" to "off" and "off" to "on"
*Parameters*: none
*Returns*: void 

### setGridSpacing()  
*Description*: Set the size of spacing on the grid  
*Parameters*: float spacing  
*Returns*: void  

### toggleComments()   
*Description*: Toggles comments from "on" to "off" and "off" to "on"  
*Parameters*: None
*Returns*: Void

**OBJECT CREATION RELATED FUNCTIONALITY**  

### createShape ()  
*Description*: Creates a shape on the DrawSpace. Returns boolean of if action was successful.  
*Parameters*: float x, float y, char shape | Enter 'r' for rectangle and 'e'  for circle/ellipse  
*Returns*: boolean   

### createTextBox()   
*Description*: Creates a text box. Returns boolean of if action was successful.    
*Parameters*: float x, float y, String str, String font, float textSize  
*Returns*: boolean  

### createComment()   
*Description*: Creates a comment. They should only be shown or not shown based on the comment toggle status. Returns boolean of if action was successful.  
*Parameters*: float x, float y, String str, String font, float textSize  
*Returns*: boolean  

###importImage()   
*Description*: Imports an image into the DrawSpace. Returns boolean of if action was successful.    
*Parameters*: float x, float y, String filename, String extension  
*Returns*: boolean  

**TOOLBAR RELATED FUNCTIONALITY**  

### selectedPan()
*Description*: Shifts all selected shapes by an amount  
*Parameters*: float x, float y  
*Returns*: void  

### setFillColor()   
*Description*: Sets the inner color of new objects to be created, not including the border    
*Parameters*: int r (red value), int g (green value), int b (blue value)  
*Returns*: Void  

### setBoarderColor()
*Description*: Sets the color of the border, of new objects to be created 
*Parameters*: int r (red value), int g (green value), int b (blue value)  
*Returns*: Void  

### setSelectedFillColor()   
*Description*: Sets the inner color of selected objects, not including the border    
*Parameters*: int r (red value), int g (green value), int b (blue value)  
*Returns*: Void  

### setSelectedBorderColor()
*Description*: Sets the color of the border, of new objects to be created 
*Parameters*: int r (red value), int g (green value), int b (blue value)  
*Returns*: Void  

### getSelectedFillColors()  
*Description*: Returns an ArrayList of int[] representing fill colors of selected objects  
*Parameters*: None  
*Returns*: ArrayList<int[]>  

### getSelectedBoarderColors()  
*Description*: Returns an ArrayList of int[] representing border colors of selected objects  
*Parameters*: None  
*Returns*: ArrayList<int[]>  

### rotate()   
*Description*: Rotates a selected shape by a certain number of degrees   
*Parameters*: float ao   
*Returns*: Void   

### singleSelect()
*Description*: Selects an object at the position of the user's mouse. Only one object can be selected.     
*Parameters*: float x, float y  
*Returns*: Void   

### multiSelect()  
*Description*: Selects an object at the position of the user's mouse. Multiple objects can be selected.     
*Parameters*: float x, float y  
*Returns*: Void   

### deleteSelected()  
*Description*: Deletes objects selected. Returns boolean of if action was successful.
*Parameters*: None  
*Returns*: boolean  

### deleteLast()  
*Description*: Deletes the last object created  
*Parameters*: None  
*Returns*: void  

### restoreLast()  
*Description*: Restores the last object trashed  
*Parameters*: None  
*Returns*: void  

### clear()  
*Description*: Deletes all objects on the DrawSpace  
*Parameters*: None  
*Returns*: Void  

### copy()
*Description*: Copies a shape that is selected. Returns boolean of if action was successful.  
*Parameters*: None  
*Returns*: boolean  

### paste()  
*Description*: Pastes a shape that has been copied.  
*Parameters*: None
*Returns*: Void  

**DRAWING RELATED FUNCTIONALITY**

### setThickness()  
*Description*: Sets the thickness of shape borders for newly-drawn shapes  
*Parameters*: int size  
*Returns*: void   

**SAVE/LOAD/EXPORT RELATED FUNCTIONALITY**  

### exportAs()  
*Description*: Export an image of the DrawSpace  
*Parameters*: String saveName, String extension | make sure to include the dot in the xtension  
*Returns*: void

# Shapes  

## Ellipse   
class **Ellipse** extends **ColorfulObject**  

### Ellipse()  
*Description*: A constructor that creates a new Ellipse object  
*Parameters*: sketch, float x, float y, float w, float h, int[] fillColor, int[] borderColor | Sketch, x, y, fillColor, and borderColor are set in Superclass  
*Returns*: Ellipse  

### Ellipse()  
*Description*: A constructor that creates a new Ellipse object  
*Parameters*: sketch, float x, float y, float d, int[] fillColor, int[] borderColor  
*Returns*: Ellipse  

### Ellipse()  
*Description*: A constructor that creates a new Ellipse object  
*Parameters*: sketch, float x, float y, int[] fillColor, int[] borderColor  
*Returns*: Ellipse  

## Rectangle
class **Rectangle** extends **ColorfulObject**  

### Rectangle()  
*Description*: A constructor that creates a new Rectangle object  
*Parameters*: sketch, float x, float y, float w, float h, int[] fillColor, int[] borderColor  
*Returns*: Rectangle   

### Rectangle()  
*Description*: A constructor that creates a new Rectangle object  
*Parameters*: sketch, float x, float y, float d, int[] fillColor, int[] borderColor  
*Returns*: Rectangle   

### Rectangle()  
*Description*: A constructor that creates a new Rectangle object  
*Parameters*: sketch, float x, float y, int[] fillColor, int[] borderColor  
*Returns*: Rectangle   

## ShapeFactory
public class *ShapeFactory*  

### createShape()   
*Description*: Creates a shape based on the user-input char. 'e' corresponds to Circle, 'r' corresponds to Rectangle.  
*Parameters*: float x, float y, char shape, int[] fillColor, int[] borderColor  
*Returns*: null  

### createEllipse()  
*Description*: Creates an Ellipse object  
*Parameters*: float x, float y, float d, int[] fillColor, int[] borderColor  
*Returns*: Ellipse  

### createCircle()  
*Description*: Creates a circle, which is an Ellipse object  
*Parameters*: float x, float y, float d, int[] fillColor, int[] borderColor  
*Returns*: Ellipse  

### createCircle()  
*Description*: Creates a circle, which is an Ellipse object  
*Parameters*: float x, float y, int[] fillColor, int[] borderColor  
*Returns*: Ellipse  

### createRect()    
*Description*: Creates a Rectangle object  
*Parameters*: float x, float y, float w, float h, int[] fillColor, int[] borderColor  
*Returns*: Rectangle    

### createSquare()    
*Description*: Creates a square, which is a Rectangle object  
*Parameters*: float x, float y, float d, int[] fillColor, int[] borderColor  
*Returns*: Rectangle    

### createRect()    
*Description*: Creates a Rectangle object  
*Parameters*: float x, float y, int[] fillColor, int[] borderColor  
*Returns*: Rectangle   

# shapes  

No code for this exists yet: documentation to be added