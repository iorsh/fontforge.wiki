# Broken stuff
## Font View
* Resize fits loosely - also check `gnome-terminal` for grid resize technique
* Scrolling not consistent

# DrawingArea scroller
* Responds to mouse scroll over scrollbar 
* Responds to mouse scroll over drawing area
* Ignores up/down arrows (scrollbar doesn't get focus)
* Responds to dragging the bar with mouse
* Responds to clicking the trough above or below the bar - response differs across systems
    * Either bring bar to the clicked position
    * Or jump up/down in a page-up / page-down manner
* Doesn't directly respond to up/down arrow or page up/down - the selection changes and causes thumb reposition