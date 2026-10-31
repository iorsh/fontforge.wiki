# Preview tab
Everything is measured in points (1/72 inch), scaled to selected paper size. Preview panel displays page scaled according to dialog size, pixel size not guaranteed. Result eventually meant for printing.
* Font name selection - remove. Current UI convention is to show only the current document.
* AA (antialiasing) - remove. The smoothing techniques have advanced, there is ClearType. We can't really know how the font would look on different devices and systems, and there is no performance issue anymore. Just let Cairo and FreeType do their magic.
* Format (pfb, otf, ttf etc) - remove. Pfb is dead, otf/ttf should be decided by outline format (2D or 3D splines). Replaced by "Rendering method".
* Rendering method - consider adding selection [Cairo / FreeType without hinting / FreeType with hinting]. Does if affect resulting PDF?
* Shaper - driven by preference
* Features, languages - keep for shaper
* [Full font display / full page glyph / sample text] - add selection. Multisize glyphs irrelevant for scalable printing.
* Size (pointsize) - mention points explicitly, applies to Full Font Display
* Text - keep small edit widget with pop-down multiline edit. **Currently multiline edit supports rich text and OT feature selection per text interval.**
* Hamburger button for pop-up menu. **What are the items?** `open-menu-symbolic`, see `GtkMenuButton` widget
* DPI - remove, irrelevant for scalable printing.
* Refresh - remove, should be immediate and automatic.
* Setup - remove, now part of system printing tab.

# Display tab
Shows font as expected to appear on screen. Glyph size driven by pixels.
* Antialiasing - not needed, will be part of rendering method
* Rendering method - [Cairo / FreeType without hinting / FreeType with hinting]
* Font display
    * Multisize display (same glyph in many sizes)
    * Multisize display (same line in multiple sizes)
    * Sample text
* Text
* Size (pixel size) - mention pixels explicitly, editable for sample text only

# Todos
* [X] rich text size
* [X] rich text weight
* [X] rich text remove all formatting
* [X] rich text decode escape sequences
* [X] rich text select applicable controls
* [X] harfbuzz
* [X] language + features
* [ ] vertical text
* [X] glyph display scaling modes
* [X] paste rich text
* [X] save and load rich text - RichTextManager
* [ ] rich text menu: undo/cut/copy/paste/save as/import/save random/save as image
* [X] refactor cairo printer pagination / page draw
* [ ] Fix rendering of horizontal line
* [X] CSS (including tooltips)
* [X] show glyph selection only
* [X] mouse scroll on the page to PgUp/PgDn
* [X] scale UI rich text, Ctrl+mouse scroll to change the scaling
* [X] auto adjust Windows registry
* [X] Fix rich-text popover in Windows
* [X] Optimize Cairo printer activation
* [X] Remove legacy dialog
* [X] Set parent window
* [X] Support in all views
* [X] Use legacy sample text
* [X] Update documentation
* [X] Review TODOs
* [ ] Valgrind
* [ ] Wrong stack panel shown when opening Print dialog again

# Notes
Print UI documentation: https://fontforge.org/docs/ui/dialogs/display.html

Windows legacy dialog enable: https://www.winhelponline.com/blog/restore-legacy-print-dialog-windows-11/
```
reg add "HKCU\Software\Microsoft\Print\UnifiedPrintDialog" /v "PreferLegacyPrintDialog" /d 1 /t REG_DWORD /f
```

`Ctrl+Shift+S` screenshot functionality not needed. System tools should be used instead.