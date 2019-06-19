## Other Properties
### Color
Use **Color** property to paint Svg path and if you are using **SVGPaintStyle** option **FillAndStroke** then ensure you don't leave **Color** property empty else it will use ***default*** color **Black**.
>**Note:** By default **SVGPaintStyle** is set to **Fill** so you don't needed to set it again if you just want to color Svg path without stroke.
### StrokeColor
Use **StrokeColor** property to paint stroke on Svg path. You also need to set **SVGPaintStyle** option to **FillAndStroke** or **Stroke**. Otherwise, Svg path won't be painted with **StrokeColor**. 
>**Note:** By default **StrokeColor** is set to **Red**. 
### StrokeWidth
Use **StrokeWidth** property to size stroke on Svg path. You need to use positive values to make it work. For example if you use value less then **0.00f** then it will automatically use **.500f** as a  **StrokeWidth** .