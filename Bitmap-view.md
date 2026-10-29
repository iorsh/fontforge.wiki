# TODOs:

* [ ] Hide color picker tool for b/w bitmaps
* [ ] Support change width / vwidth with cursor
* [ ] Ctrl + mouse wheel for zooming
* [ ] Fix small scales when zooming-out
* [ ] After selection made by pointer tool, cursor should be "all-scroll" or "move" over it 
* [ ] Persistent state (toolbar, palettes expanded/collapsed, layers states). Some are in invisible config
* [ ] Session-persistent state is per open font generally
* [ ] Fix RMB menu problems - tool cursor, tool start point

# Mouse actions

* Draw (Set / clear) pixels tool
* Eyedropper tool (Alt+draw pixels)
* On primary button or ctrl+primary button tool change - redraw tools
* BVToolsSetCursor(): shift or ctrl + mouse wheel - magnify / minify
* Magnify + windows key = minify
* (pencil or line ) and windows key = eyedropper

* BVMouseDown()- real action: RMB -> popup menu
* pointer tool -> BCFlattenFloat()
* pointer tool: change width / vwidth next to width / height lines (earlier only bitmap, not SC too)