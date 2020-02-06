> Incomplete Documentation: This document is not finished and only includes a description of the [Home screen](https://github.com/Software-Engineering-Spring-2020/NewCollegePaint/wiki/Screens-and-UI#home) so far.

> All graphics are SVGs. If you open the image in a new tab, you can zoom without rasterization, select text, etc. Where possible, I've used Unicode icons instead of custom images.

> It is strongly recommended to read the [Glossary](https://github.com/Software-Engineering-Spring-2020/NewCollegePaint/wiki/Glossary) or have it handy before reading this document.

## Home
![Home](https://raw.githubusercontent.com/Software-Engineering-Spring-2020/NewCollegePaint/gh-pages/Functional%20Specification/Mockups/Home.svg?sanitize=true)

This is the primary page of the New College Paint application, and it appears when you first open the application. 

On top is the operating system's application bar. This allow users to minimize, maximize/restore down, or close out the application.

> Technical note: The `setTitle()` function can be used to name the application window in Processing. [Learn more](https://processing.org/reference/setTitle_.html)

Beneath this is New College Paint's dynamic menu. This menu changes based on the condition of the application. Clicking on icons with the left mouse button on this menu causes certain actions to occur. On the Home screen, this menu contains the following, from left to right:

1. ☰ A hamburger icon that links to the [Home with Hamburger Dropdown screen](https://github.com/Software-Engineering-Spring-2020/NewCollegePaint/wiki/Screens-and-UI#home-with-hamburger-dropdown).

> Open issue: What should default sizes and colors be?

2. ✏️ A pencil icon that creates a single 1 unit by 1 unit black square object in the center of the drawing canvas and selects that object.
3. ◼ A medium black square icon that creates a black square with side lengths 10 in the center of the drawing canvas and selects that object.
4. ▲ A medium black triangle icon that creates a black triangle with side lengths 10 in the center of the drawing canvas and selects that object.
5. ⬤ A medium black circle icon that creates a black circle with diameter 10 in the center of the drawing canvas and selects that object.

> Open issue: What happens when a user picks the star icon?

6. ★ A medium black star icon that links to a screen (yet unmade) that allows users to specify the number of sides the polygon has. The sides of the created object will each have length 10. When the object is created, it will be in the center of the drawing canvas and selected.

> Open issue: How should curves be created and edited?

7. ～ A black squiggle icon that creates a basic Bézier curve of length 10 in the center of the drawing canvas and selects that object.

> Incomplete Documentation: There is not yet a screen for editing text box objects.

8. T A black capital T in 'Times New Roman' that creates a text box object in the center of the drawing canvas and selects that object.

9. A checkbox with the caption 'Display Grid'. When ticked, the box links to the [Home with Grid](https://github.com/Software-Engineering-Spring-2020/NewCollegePaint/wiki/Screens-and-UI#home-with-grid) screen.

Beneath the dynamic menu is a grey space that contains the drawing canvas. The drawing canvas is a white rectangle. Users place and modify objects on the drawing canvas to create pictures.

> Open issue: What should happen when the user hovers over an object?

The blue circle is an object on the drawing canvas, a shape that a user has created. If the user clicks an object, they are linked to the [Home with Single Object Selected screen](https://github.com/Software-Engineering-Spring-2020/NewCollegePaint/wiki/Screens-and-UI#home-with-single-object-selected).

## Home with Grid
![Home with Grid](https://raw.githubusercontent.com/Software-Engineering-Spring-2020/NewCollegePaint/gh-pages/Functional%20Specification/Mockups/Home%20with%20Grid.svg?sanitize=true)
> Poor Documentation: Grids are very difficult to create using [Pencil](https://pencil.evolus.vn/Downloads.html). Each grid box should be exactly X by X units.

## Home with Hamburger Dropdown
![Home with Hamburger Dropdown](https://raw.githubusercontent.com/Software-Engineering-Spring-2020/NewCollegePaint/gh-pages/Functional%20Specification/Mockups/Home%20with%20Hamburger%20Dropdown.svg?sanitize=true)

## Home with Single Object Selected
![Home with Single Object Selected](https://raw.githubusercontent.com/Software-Engineering-Spring-2020/NewCollegePaint/gh-pages/Functional%20Specification/Mockups/Home%20with%20Single%20Object%20Selected.svg?sanitize=true)

## Home with Single Object Selected and Color Dropdown
![Home with Single Object Selected and Color Dropdown](https://raw.githubusercontent.com/Software-Engineering-Spring-2020/NewCollegePaint/gh-pages/Functional%20Specification/Mockups/Home%20with%20Single%20Object%20Selected%20and%20Color%20Dropdown.svg?sanitize=true)

## Home with Single Object Selected and Color Popup
![Home with Single Object Selected and Color Popup](https://raw.githubusercontent.com/Software-Engineering-Spring-2020/NewCollegePaint/gh-pages/Functional%20Specification/Mockups/Home%20with%20Single%20Object%20Selected%20and%20Color%20Popup.svg?sanitize=true)

## Home with Multiple Objects Selected
![Home with Multiple Objects Selected](https://raw.githubusercontent.com/Software-Engineering-Spring-2020/NewCollegePaint/gh-pages/Functional%20Specification/Mockups/Home%20with%20Multiple%20Objects%20Selected.svg?sanitize=true)

## Home with Group Selected
![Home with Group Selected](https://raw.githubusercontent.com/Software-Engineering-Spring-2020/NewCollegePaint/gh-pages/Functional%20Specification/Mockups/Home%20with%20Group%20Selected.svg?sanitize=true)