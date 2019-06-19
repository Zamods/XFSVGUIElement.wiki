## PointScale
**PointScale** property allows user to rescale their Svg according to given value. **PointScale** uses **SVGScaleOptions** of **RatioScale** ***<-- Default Option*** and changes size of Svg according to ratio and also takes in account for **StrokeWidth**. Let's look at code example:

     float ratio = Math.Min(xRatio, yRatio);
     svgCanvas.Scale(ratio + this.PointScale - this.StrokeWidth);
**xRatio** and **YRatio** are calculated as of such:

     float xRatio = imageInfo.Width / svgBounds.Width;
     float yRatio = imageInfo.Height / svgBounds.Height;

As you can see that we get **xRatio** by dividing ***imageInfo.Width**** with ***svgBounds.Width*** and **yRatio** by dividing ***imageInfo.Height***** with ***svgBounds.Height***. We then use **Math.Min(value,value)** to find lowest value among **xRatio** and **yRatio**. Once, we have that lowest value we consider it as **Ratio**. Now you notice that when we scale our **svgCanvas**, we account for **PointScale** value which is added according to arthmatic rules so negative value will reduce size and positive value will increase size. Now, it deducts **StrokeWidth** so that svg won't go out of bounds. Although, default value for **StrokeWidth** is **0.0** .
Code example for using **PointScale** in XAML:

    <local:SVGUIElement ResourceId="XFSVGUIElement.UISvgs.Car.txt"
    Color="Blue" SVGPaintStyle="FillandStroke" StrokeWidth=".2" PointScale="-15"  />

>**Note:** *Width of paint surface according to device screen dimensions.
	>**Height of paint surface according to device screen dimensions.
