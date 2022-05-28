The original Lotus 1-2-3 for UNIX required an [EGA](https://en.wikipedia.org/wiki/Enhanced_Graphics_Adapter) or [Hercules](https://en.wikipedia.org/wiki/Hercules_Graphics_Card) card to draw graphs. That isn't going to work today.

The solution we use is replacing the graphics routines with a library called ttydraw, based on [libcaca](http://caca.zoy.org/wiki/libcaca). This is surprisingly effective, and draws graphs using ASCII art.


![graphs](https://user-images.githubusercontent.com/123814/170833602-4924bde6-defc-4fb8-b7a4-0cb1e7052e43.gif)

# Using Graphs

The standard shortcut to view a graph is <kbd>F10</kbd>. If you don't configure any options, Lotus will try to guess what you want. If you want to change options, such as labels, colors, ranges then use the `/Graph` menu.