The original Lotus 1-2-3 for UNIX required an [EGA](https://en.wikipedia.org/wiki/Enhanced_Graphics_Adapter) or [Hercules](https://en.wikipedia.org/wiki/Hercules_Graphics_Card) card to draw graphs. That isn't going to work today.

The solution we use is replacing the graphics routines with a library called ttydraw, based on [libcaca](http://caca.zoy.org/wiki/libcaca). This is surprisingly effective, and draws graphs using ASCII art.

![123-sinewave](https://user-images.githubusercontent.com/123814/170833723-b51bda4f-91b0-4ea9-aeb3-903777f2c69e.gif)


# Using Graphs

The standard shortcut to view a graph is <kbd>F10</kbd>. If you don't configure any options, Lotus will try to guess what you want. If you want to change options, such as labels, colors, ranges then use the `/Graph` menu.

# Hatching
# Colors
# Graph Types
# Ranges
# Legends