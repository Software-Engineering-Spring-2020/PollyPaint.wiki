# Backend
# Main backend files

The only class accessible from the frontend is Window. All needed DrawSpace functionality is in this class. Other classes are protected and only accessible within the backend package.

Note that the x and y positions in the backend are different from the frontend. The backend uses relational fractions, and the frontend uses coordinates. See "translateCoordinates()" in the DrawSpace class for information on how positions are translated from the frontend to backend.

xo, yo, and basically any letter +o is represents translation or distance of change.

## ColorfulObject
protected abstract class **ColorfulObject** extends **PollyObject** implements **Serializable**  

An PollyObject that has border and/or fill color

### ColorfulObject()
*Description*: A constructor that creates a new ColorfulObject  
*Parameters*: sketch, float x (x position), float y (y position), int[] fillColor, int[] boarderColor | Sets the sketch, x position, and y position in Superclass  
*Returns*: A ColorfulObject   

### setBoarderColor()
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

### withinScope()  
*Description*: Determines if an x and y position is within the DrawSpace  
*Parameters*: float x, float y
*Returns*: Boolean  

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

### addObject()  
*Description*: Add an object to the DrawSpace. Returns boolean of if action was successful.  
*Parameters*: PollyObject shape  
*Returns*: boolean  

### removeObject()  
*Description*: Removes an object from the DrawSpace. Returns boolean of if action was successful.  
*Parameters*: PollyObject shape  
*Returns*: boolean  

### indexOf()  
*Description*: Returns the index of a PollyObject from the list of objects in the DrawSpace  
*Parameters*: PollyObject shape  
*Returns*: int  

### getShape()  
*Description*: Returns a shape of a certain index from the list of objects in the DrawSpace  
*Parameters*: int i  
*Returns*: PollyObject  

### addComment()  
*Description*: Adds a comment to list of objects in the DrawSpace. Returns boolean of if action was successful.    
*Parameters*: PollyObject Shape  
*Returns*: boolean  

### removeComment()  
*Description*: Removes a comment to list of objects in the DrawSpace. Returns boolean of if action was successful.    
*Parameters*: PollyObject Shape  
*Returns*: boolean  

### getComment
*Description*: Returns a comment of a certain index from the list of comments in the DrawSpace  
*Parameters*: int i  
*Returns*: PollyObject  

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
protected class **group** extends **PollyObject** implements **Serializable**    

### Group()  
*Description*: A constructor that creates a new Group object.  
*Parameters*:  sketch, float x (x position), float y (y position) | Sets the x and y positions in Superclass 
*Returns*: A Group object  

### display()
Currently blank function  

### pan()  
*Description*: Pans all the objects in the group  
*Parameters*: float xo, float yo  
*Returns*: void  

## resize()  
Currently blank function  

## NonShape  
public abstract class **NonShape** extends **ColorfulObject**  

### NonShape()  
*Description*: A constructor that creates a new NonShape object  
*Parameters*: sketch, float x, float y, float strokeWeight, int[] fillColor, int[] boarderColor | All set in superclass  
*Returns*: NonShape  

### setSettings()  
*Description*: Sets the settings of NonShape  
*Parameters*: None  
*Returns*: void  

### setStrokeWeight()  
*Description*: Sets the stroke weight of the NonShape  
*Parameters*: float wgt  
*Returns*: void

### setBoarderColor()  
*Description*: Sets border color of NonShape  
*Parameters*: int r, int g, int b  
*Returns*: void  

### setFillColor()  
*Description*: Sets fill color of NonShape  
*Parameters*: int r, int g, int b  
*Returns*: void  

### display()  
*Description*: Displays NonShape  
*Parameters*: None  
*Returns*: void  

### pan()  
*Description*: Pans NonShape  
*Parameters*: float xo, float yo  
*Returns*: void  

### setRelativeRotate()  
*Description*: Rotates NonShape  
*Parameters*: float ro  
*Returns*: void 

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
This function is blank

### withinScope()   
*Description*: Checks to see if coordinates are within bounding box of the object   
*Parameters*: float x, float y  
*Returns*: boolean

### display()   
*Description*: Displays a PollyObject on the DrawSpace
*Parameters*: none
*Returns*: void   

### getBoundingBoxPoints()  
*Description*: Generates four bounding box points around PollyObject, using width and height. Points are not rotated if the PollyObject is rotated.    
*Parameters*: none
*Returns*: PVector[] | Array is four points long  

### getRotatedBoundingBoxPoints()  
*Description*: Generates four bounding box points around PollyObject, using width and height. Corresponds with a rotated PollyObject.    
*Parameters*: none
*Returns*: PVector[] | Array is four points long  

### rotateAbout()  
*Description*: Rotates PollyObject around a point  
*Parameters*: PVector rotatePoint, PVector anchor, float degree  
*Returns*: Pvector  

### display()  
Function is empty

### pan()  
*Description*: Changes PollyObject's position by an x and y value   
*Parameters*: float xo, float yo  
*Returns*: void

### resize()  
*Description*: Resizes PollyObject by a certain factor
*Parameters*: float factor   
*Returns*: void  

## Shape  
public abstract class **Shape** extends **ColorfulObject** implements **Serializable**

### Shape()  
*Description*: A constructor to create a new Shape object  
*Parameters*: sketch, float x, float y, float strokeWeight, int[] fillColor, int[] boardercolor  
*Returns*: Shape  

### setSettings()  
*Description*: Sets the settings of Shape  
*Parameters*: None  
*Returns*: void  

### setStrokeWeight()  
*Description*: Sets the stroke weight of Shape  
*Parameters*: float wgt  
*Returns*: void

### setBoarderColor()  
*Description*: Sets border color of Shape  
*Parameters*: int r, int g, int b  
*Returns*: void  

### setFillColor()  
*Description*: Sets fill color of Shape  
*Parameters*: int r, int g, int b  
*Returns*: void  

### display()  
*Description*: Displays Shape | calls super.display()    
*Parameters*: None  
*Returns*: void  

### setRelativeRotate()  
*Description*: Sets relative rotate  
*Parameters*: float ro  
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
*Parameters*: String saveName, String extension | make sure to include the dot in the extension  
*Returns*: void  

# Objects  

## Comment  
class **Comment* extends **TextBox** implements **Serializable**

### Comment()  
*Description*: A constructor that creates a new Comment  
*Parameters*: sketch, float x, float y, int[] fillColor, int[] boarderColor, String str, String font, float textSize | Sets values in superclass
*Returns*: Comment  

### setSource()  
*Description*: Sets source for Comment  
*Parameters*: PollyObject source
*Returns*: void  

### display() 
*Description*: Displays Comment | calls method in superclass  
*Parameters*: None  
*Returns*: void  

## Curve  
Currently blank

## Ellipse   
class **Ellipse** extends **ColorfulObject** implements **Serializable**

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

## FreeForm  
class **FreeForm** extends **Shape**  

### FreeForm()  
*Description*: A constructor that creates a new FreeForm object  
*Parameters*: sketch, float x, float y, ArrayList<PVector> points, float strokeWeight, int[] fillColor, int[] boarderColor   
*Returns*: FreeForm  

### createShape()  
*Description*: Creates a FreeForm shape from an ArrayList of PVector points  
*Parameters*: ArrayList<PVector> points  
*Returns*: void

## Image  
class **Image** extends **PollyObject** implements **Serializable**  

### Image()  
*Description*: A constructor that creates a new Image object  
*Parameters*: sketch, float x, float y, String filename, String extension  | sets sketch, x, y in superclass  
*Returns*: Image  

### display()  
*Description*: Displays image  
*Parameters*: None  
*Returns*: Void  

### resize()  
This function is blank  

## PollyGon  
class **PollyGon** extends **Shape**  

### PollyGon()  
*Description*: A constructor to create a new PollyGon object  
*Parameters*: sketch, float x, float y, ArrayList<PVector> points, float strokeWeight, int[] fillColor, int[] boarderColor
*Returns*: PollyGon  

### createShape   
*Description*: Creates a PollyGon from an ArrayList of PVector points  
*Parameters*: ArrayList<PVector> points  
*Returns*: void  

## Rectangle
class **Rectangle** extends **Shape** implements **Serializable**  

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

## TextBox  
protected class **TextBox** extends **ColorfulObject** implements **Serializable** 

### TextBox()  
*Description*: A constructor that creates a new TextBox object  
*Parameters*: sketch, float x, float y, int[] fillColor, int[] boarderColor, String str, String font, float textSize | sketch, x, y, fillcolor, boarderColor set in superclass  
*Returns*: TextBox

### display()  
*Description*: Displays TextBox  
*Parameters*: none  
*Returns*: void  

## Triangle  
This class is blank  

## ObjectFactory
public class *ObjectFactory*  

### importImage  
*Description*: Creates an image from a file  
*Parameters*: float x, float y, String filename, String extension   
*Returns*: Image  

### createTextBox  
*Description*: Creates a TextBox  
*Parameters*: float x, float y, int[] fillColor, int[] boarderColor, String str, String font, float textSize   
*Returns*: TextBox  

### createComment 
*Description*: Creates a Comment  
*Parameters*: float x, float y, int[] fillColor, int[] boarderColor, String str, String font, float textSize   
*Returns*: TextBox  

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

### createFreeForm  
*Description*: Creates a FreeForm object  
*Parameters*: float x, float y, ArrayList<PVector> points, float strokeWeight,  int[] fillColor, int[] boarderColor  
*Returns*: FreeForm  

### createLine  
*Description*: Creates a Line 
*Parameters*: float x, float y, ArrayList<PVector> points, float strokeWeight,  int[] fillColor, int[] boarderColor    
*Returns*: Line  

### createPollyGon  
*Description*: Creates a PollyGon  
*Parameters*: float x, float y, ArrayList<PVector> points, float strokeWeight,  int[] fillColor, int[] boarderColor  
*Returns*: PollyGon  