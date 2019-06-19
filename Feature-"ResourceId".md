## ResourceId

**ResourceId** is very important property for **SVGUIElement** to work because this property tells the location of **Svg** path. If **ResourceId** is left empty, then it will either result in compilation error or **SVGUIElement** will not be visible on **ContentPage**. 

### ResourceId Format

    <local:SVGUIElement ResourceId="XFSVGUIElement.UISvgs.Triangle.txt" Color="Blue" SVGPaintStyle="Fill" />
Here, you can see that **ResourceId** contains the name of project ***"XFSVGUIElement"*** then folder in which svg paths are stored ***"UISvgs"*** and then name of the file itself ***"Triangle.txt"*** . 
So, Here's the format `ResourceId="MyProject.MySvgs.CircleSvg.txt"`.

> **Note:** Always set **Build Action** for Svg file as **Embedded Resource** .
