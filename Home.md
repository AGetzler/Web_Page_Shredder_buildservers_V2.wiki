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

### global variables
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/overview%20of%20global%20variables.PNG)
* html - the raw html text of the incoming MIT summary page
* servers - a list of all the build server IP addresses 
* statuses - a list of the statuses (UP/DOWN) of those servers
* building - a list of the number of builds currently running on each server
* limits - a list of the maximum number of allowable simultaneous builds on each server
* available_limits - a list of the maximum number of allowable simultaneous builds on only the UP servers
* total_running - sum of global **building**
* total_available - sum of global **available_limits**


## extract_stats
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/extract_stats.png)
This takes as input the raw html text from the MIT server overview web page, just arrived.  Its outputs are in the global variables.

## The shred procedure
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/shred.png)
This accepts 
* the text of a web page
* the prefix that appears in front of each part we want on the current pass
* the suffix that appears right after each wanted part.
It outputs a list of the text parts that appears between each prefix and its matching suffix.

This procedure would be run repeatedly over the web text, to produce parallel lists of hopefully the same length, the columns of what would be a table extraction, one column per pass.  Combining the columns is  optional, and could be done in a separate procedure.  That's not needed for this app.

## available_limits
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/available_limits.png)
This accepts
* a list of statuses of servers (UP/DOWN)
* the limits of those servers

It returns a list of limits of the servers in UP status.

Currently, all the MIT build servers are in the UP status.  When I coded this, some of theme were DOWN.  That affects how to calculate availability, so I had to use this procedure to calculate the total maximum capacity only of servers that were up.  The result is a list of maximum capacities of the servers that are up, ready to pass to the SUM procedure.

## The one line summary of all stats
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/summary.png)
This takes as input:
* global total_running
* the list global available_servers

## A general purpose list sum procedure
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/sum.png)
This takes as input a list of numbers, and returns their sum.

## A custom percentage procedure, taking a given numerator over the sum of a given list.
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/pct.png)

The result is in the range 0-100.

## Background color setting based on percentage:
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/BGcolor.png)
Cutoffs are 
90% and over: red
80-89% : yellow
Under 80% : green


## General purpose bar graph drawing procedure:
![](https://github.com/AGetzler/Web_Page_Shredder_buildservers_V2/blob/main/draw_bar_graph.png)
Inputs are three lists of equal length:
* labels - text to be written along the left base of each bar
* x_values - a list of the amplitudes for each bar, in range 0-limit(n)
* limits - the full width limit of each bar, in case different scales are needed for each bar.  Unnecessary for this app.




















