## SVGScaleOptions
**SVGScaleOptions** controls the diemensions of a drawn svg on canvas. It ensures that svg is scaled properly such that it looks exactly as user want. However, there are two option that user can choose from as follows:
- RatioScale - Check **PointScale** for details.
- AspectRatioScale

### AspectRatioScale
Unlike, **RatioScale** , **AspectRatioScale** allows user to modify Svg height and width independently. It calculates aspect ratio of width and height so that Svg shape stays according to aspect ratio of Svg. Now, Let's see how it works in code example below:

    float xAspectRatio = ((xRatio / (xRatio + yRatio)) * 10 ) + 10;
    float yAspectRatio = ((yRatio / (xRatio + yRatio)) * 10 ) + 10;
    svgCanvas.Scale(xAspectRatio * this.CustomWidth, yAspectRatio * this.CustomHeight);

**xRatio** and **YRatio** are same as used in **RatioScale** but instead of using lowest value, we sum **xRatio** and **YRatio** then calculate their respective ratios by dividing each of them by the sum. After we get respective ratio it is multiplied by **10** to convert it from **decimals** to **real number**. Then we add **10** more so we get scaled Svg according to aspect ratio and allows as to use smaller values to control Svg size. 
#### CustomWidth & CustomHeight
**CustomWidth & CustomHeight** is set to **1** by default which means it is same as **PointScale**. However, use **CustomWidth & CustomHeight** to fine tune or change ratio of Svg according to your needs.
Let's see Xaml code example for this application:

     <local:SVGUIElement ResourceId="XFSVGUIElement.UISvgs.Car.txt" 
     Color="Blue" SVGPaintStyle="Fill" CustomHeight="1.1" CustomWidth="1.05"/>

 
>**Note:** **CustomWidth & CustomHeight** are very sensitive properties, so use decimal values to change the size.