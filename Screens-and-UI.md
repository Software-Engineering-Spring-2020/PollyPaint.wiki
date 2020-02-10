> Incomplete documentation: This document is not finished and only includes a description of the [Home screen](#home) so far.

> All graphics are SVGs. If you open the image in a new tab, you can zoom without rasterization, select text, etc. Where possible, I've used Unicode icons instead of custom images.

> It is strongly recommended to read the [Glossary](./Glossary) or have it handy before reading this document.

## Home
![Home](https://raw.githubusercontent.com/Software-Engineering-Spring-2020/PollyPaint/gh-pages/Functional%20Specification/Mockups/Home.svg?sanitize=true)

This is the primary page of the Polly Paint application, and it appears when you first open the application. 

On top is the operating system's application bar. This allow users to minimize, maximize/restore down, or close out the application.

> Technical note: The `setTitle()` function can be used to name the application window in Processing. [Learn more](https://processing.org/reference/setTitle_.html)

Beneath this is a row of buttons. This is Polly Paint's workspace menu. The workspace menu contains two sections: on the left, there are three buttons that relate to file management. Aligned to the right, there are buttons related to the draw space. Clicking on the buttons with the left mouse button causes the below actions to occur:

On the left side (organized from left to right):

1. 💾 A floppy disk icon. Pressing the button with this icon saves a Polly Paint file that contains the information of the 
2. 📂 An open folder icon. Pressing the button with this icon opens the file dialogue to allow users to select and open a Polly Paint file to the current workspace.
3. 📥 An inbox tray icon. Pressing the button with this icon opens the file dialogue to allow users to select and import a PNG, JPG, SVG, or PDF file to the current draw space as an object.
4. 📤 An outbox tray icon. Pressing the button with this icon exports JPG, PNG, and PDF files containing the objects in the draw space to allow users to share or print their artwork.

On the right side (again organized from left to right):

1. ▦ A grid icon. Ticking the box next to the grid icon will cause a grid to display and link to the [Home with Grid](#home-with-grid) screen.

Beneath this and to the left is Polly Paint's object creation menu organized in a vertical column. The icons Clicking on buttons with these icons with the left mouse button causes certain actions to occur. These buttons and their corresponding actions are below (organized from top to bottom).

> Open issue: What should default sizes and colors be?

1. ✏️ A pencil icon that creates a single 1 unit by 1 unit black square object in the center of the draw space and selects that object.
2. ◼ A medium black square icon that creates a black square with side lengths 10 in the center of the draw space and selects that object.
3. ▲ A medium black triangle icon that creates a black triangle with side lengths 10 in the center of the draw space and selects that object.
4. ⬤ A medium black circle icon that creates a black circle with diameter 10 in the center of the draw space and selects that object.

> Open issue: What happens when a user picks the star icon? This icon might not be necessary since our client was happy with being able to create almost any shape out of the other tools.

5. ★ A medium black star icon that links to a screen (yet unmade) that allows users to specify the number of sides the polygon has. The sides of the created object will each have length 10. When the object is created, it will be in the center of the draw space and selected.

> Open issue: How should curves be created and edited?

6. ～ A black squiggle icon that creates a basic Bézier curve of length 10 in the center of the draw space and selects that object.

7. / A black line object that creates a line. After clicking this button, the user clicks once on the draw space to start creating the line and again on the draw space in a different location to create a line object between these points.

> Incomplete Documentation: There is not yet a screen for editing text box objects.

8. T A black capital T in 'Times New Roman' that creates a text box object in the center of the draw space and selects that object.

To the right of the object creation menu is a grey space that contains the lighter draw space. The draw space is a white rectangle. Users place and modify objects on the draw space to create pictures. They can use the mouse wheel to zoom in to the draw space and hold down the mouse wheel button or hold down right click and drag to pan the draw space and change what is visible.

The blue circle is an object on the draw space, a shape that a user has created. If a user hovers over an object, a lightly-colored bounding box outlines the object, If the user clicks an object, they are linked to the [Home with Single Object Selected](#home-with-single-object-selected) screen.

## Home with Grid
![Home with Grid](https://raw.githubusercontent.com/Software-Engineering-Spring-2020/PollyPaint/gh-pages/Functional%20Specification/Mockups/Home%20with%20Grid.svg?sanitize=true)

> Poor documentation: Grids are very difficult to create using [Pencil](https://pencil.evolus.vn/Downloads.html). Each grid box should be exactly X by X units.

## Home with Single Object Selected
![Home with Single Object Selected](https://raw.githubusercontent.com/Software-Engineering-Spring-2020/PollyPaint/gh-pages/Functional%20Specification/Mockups/Home%20with%20Single%20Object%20Selected.svg?sanitize=true)

1. ⟳ A curved arrow icon next to a text field measured in degrees. Typing into this field and pressing enter rotates the selected object by the number of degrees entered.
2. ⯐ A target icon next to two text fields measured in units that represent coordinates, `x` and `y` respectively. Typing into these fields and pressing enters moves the object to the coordinates entered.
3. A double-sided diagonal line icon next to a text field measured in percentage. Typing into this field and pressing enter scales the object relative to its initial size.

## Home with Multiple Objects Selected
![Home with Multiple Objects Selected](https://raw.githubusercontent.com/Software-Engineering-Spring-2020/PollyPaint/gh-pages/Functional%20Specification/Mockups/Home%20with%20Multiple%20Objects%20Selected.svg?sanitize=true)

## Home with Group Selected
![Home with Group Selected](https://raw.githubusercontent.com/Software-Engineering-Spring-2020/PollyPaint/gh-pages/Functional%20Specification/Mockups/Home%20with%20Group%20Selected.svg?sanitize=true)
