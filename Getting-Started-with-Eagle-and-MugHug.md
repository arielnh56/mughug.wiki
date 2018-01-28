First install Eagle etc - see the wiki page on that.

The following few things will get you started:

The board and schematic are linked. You switch between them with the SCH/BRD button on the toolbar

The green links in the schematic view are called "Nets", you create them with the green L tool, and delete them with the trashcan tool.

The board is in multiple layers. To select what layers you can see, use the Show/Hide/Edit Layers tools (blue/red/green button). You can "select none" then add the ones you want. The interesting ones for now are:

* 1 Top (copper on the top)
* 16 Bottom (copper on the bottom)
* 17 Pads (through hole parts with copper on both sides and in the hole)
* 18 Vias (these are like pads but smaller and are used to connect the top copper to the bottom)
* 19 Unrouted (nets that are not routed yet - these are the problems to solve)
* 20 Dimension (board outline)
* 21tPlace (top printing - part outlines, random text)
* 22 bPlace (bottom printing - part outlines, random text)
* 25 tNames (top printing - part names)
* 26 bNames (bottom printing - part names)
* 27 tValues (top printing - part values)
* 28 bValues (bottom printing - part values)

Converting unrouted nets to copper tracks is called "routing" and is the "blue lines connecting two green dots" button. Deleting the tracks is called "ripup" and is the button next to that. 

As an assignment, type "**RIPUP ;**"  into the command line in Eagle (the typable space above the display in the board view). This will unroute everything so you can start from scratch, move components around etc.