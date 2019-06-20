# How to use **"SVGUIElement"**

It's very easy to **SVGUIElement** in any Xamarin Forms project. You just need to copy **SVGUIElement.cs** into your project and install the following required ***nuget packages***.

* **SkiaSharp**
* **SkiaSharp.Views.Forms**

## Set Reference in Xaml
    <ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:SVGUIElement" // Change this if you changed namespace in SVGUIElement.cs
             x:Class="Your-Namespace.Your-Page">

## Initialize in Xaml
    <local:SVGUIElement ResourceId="Your-MainFolder.SubFolder.Svg.txt" Color="Blue" SVGPaintStyle="Fill" />
