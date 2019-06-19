## ResourceId

**ResourceId** is very important property for **SVGUIElement** to work because this property tells the location of **Svg** path. If **ResourceId** is left empty, then it will either result in compilation error or **SVGUIElement** will not be visible on **ContentPage**. 

### ResourceId Format

    <local:SVGUIElement ResourceId="XFSVGUIElement.UISvgs.Triangle.txt" Color="Blue" SVGPaintStyle="Fill" />
Here, you can see that **ResourceId** contains the name of project ***"XFSVGUIElement"*** then folder in which svg paths are stored ***"UISvgs"*** and then name of the file itself ***"Triangle.txt"*** . 
So, Here's the format `ResourceId="MyProject.MySvgs.CircleSvg.txt"`.

> **Note:** Always set **Build Action** for Svg file as **Embedded Resource** .

## SVGPaintStyle

**SVGPaintStyle** handles the painting style for svg. It allows user to explicitly decide how they want to color thier svg. There are three options offered by **SVGPaintStyle** as follows:
 - Fill - Paints svg with given color. **"Default Option"**
 - Stroke - Paints svg only with stroke color. 
 -   FillAndStroke - Paints svg with both color and stroke color.
  > **Note:** For **"Stroke"** option **"StrokeWidth"** property is necessary. Otherwise, Svg will be invisible.

