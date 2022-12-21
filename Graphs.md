The original Lotus 1-2-3 for UNIX required an [EGA](https://en.wikipedia.org/wiki/Enhanced_Graphics_Adapter) or [Hercules](https://en.wikipedia.org/wiki/Hercules_Graphics_Card) card to draw graphs. That isn't going to work today.

The solution we use is replacing the graphics routines with a library called ttydraw, based on [libcaca](http://caca.zoy.org/wiki/libcaca). This is surprisingly effective, and draws graphs using ASCII art.

![123-sinewave](https://user-images.githubusercontent.com/123814/170833723-b51bda4f-91b0-4ea9-aeb3-903777f2c69e.gif)


> Note: If you export your graphs as CGM files, you can use them in your [WordPerfect](https://github.com/taviso/wpunix) documents!

# Using Graphs

The standard shortcut to view a graph is <kbd>F10</kbd>. If you don't configure any options, Lotus will try to guess what you want. If you want to change options, such as labels, colors, ranges then use the `/Graph` menu.

## Graph Window

You can view a graph and a worksheet simultaneously, to do this use `/Worksheet Window Graph`

![image](https://user-images.githubusercontent.com/123814/177226424-8eebb56c-15df-42b1-9e93-d50d3f3f38d2.png)

# Hatching
# Colors
# Graph Types
# Ranges
# Legends
# Graph Tips

If you're plotting lots of data points, the labels can get crowded and difficult to read. Set the `/Graph Options Scale Skip` factor to skip every nth label. This doesn't change what data is graphed, just how the labels are displayed.

