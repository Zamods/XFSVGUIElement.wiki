# Files

Here I will discuss about files in project and its relationship with **SVG** for better understanding.

## UISvgs

**UISvgs** is a folder in the main project **XFSVGUIElement** that stores text files **.txt**. Svgs are stored as paths in text file like **M 6.7132,103.12901 13.642468,91.075013 20.6169,103.10293 Z** which will draw a triangle. You can use any vector graphic software like **"InkScape"** to acquire svg path which can be found by opening **.svg** with notepad or software alike.

Like this Svg was opened in notepad++<br/>
<img src="https://6lbhkq.by.files.1drv.com/y4mcVlnsH72f1OjhU5N2Em8PuPwK3YgEz_MCOWsh0JLzKU2jGyptLSUdXAD2564WCLXOKkGUTEoBIUu41jsyeqgTVAsYGfWNZJkbHM55pPFMOgCqe4ruSzGVe671mnHB_b_lcpnkhDrXSpNTx__Hlc-zf2Z3t4pBWP5YnBsazCZERRDKPUY_j64tz1I6CT0kSKwMWRkQDC2qHecE6GKqLbaKA?width=535&height=134&cropmode=none" width="535" height="134" />

## SVGUIElement.cs

This is code file which draws svg on canvas with certain parameters. **SVGUIElement** has inheritance of **ContentView** which means that all properties, methods and events from **ContentView** is functional on **SVGUIElement**. 

