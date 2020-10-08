Welcome to the Web_Page_Shredder_buildservers_V2 wiki!

# Purpose:
Want to watch MIT's build servers to see how close to capacity they have come? Run this app, It also has nice web page scraper code and a bar graph routine you can adapt for your own purposes.
## Sample Run:
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/Capture.PNG)

## Input page:
http://128.52.173.189:81/

![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/Formatted%20source%20page%20fragment.PNG)

## The source  html fragments of interest:
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/html%20segment%20for%20one%20server.PNG)

(The relevant text fragments are circled in red.)

## Designer:
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/Designer.PNG)

There's not much here.  There's an invisible Label for debugging response content, a summary label, and a Canvas for the bar graph.  A Clock takes samples every second from a Web component.

## Source code
[https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/Web_Page_Shredder_buildservers_V2.aia](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/Web_Page_Shredder_buildservers_V2.aia)

## Blocks Overview
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/blocks.png)

## Control flow
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/when%20Screen1%20Initialize.png)

![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/when%20Clock1%20Timer.png)

![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/refresh.png)

Both at startup and every second, we call the refresh procedure.

## When Web1 GotText
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/when%20Web1%20GotText.png)
Every time the web page view arrives, we extract a bunch of global vertical slices, one per column, with each statistic of each server.  
We get a summary of the statistics and show it in a Label.
Then we graph the server utilizations.

![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/overview%20of%20global%20variables.PNG)

## extract_stats
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/extract_stats.png)

## The shred procedure
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/shred.png)

## The one line summary of all stats
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/summary.png)

## A general purpose list sum procedure
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/sum.png)

## A custom percentage procedure, taking a given numerator over the sum of a given list.
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/pct.png)

The result is in the range 0-100.

## Background color setting based on percentage:
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/BGcolor.png)

## General purpose bar graph drawing procedure:
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/draw_bar_graph.png)



















