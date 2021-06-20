## Keyboard shortcuts
- `Ctrl+left-click` to begin dragging an item in the dock
- `Ctrl+right-click` to access preferences, move/remove the plugin
- Ubuntu Unity style application switching with `Super+[1,2,...]` (disabled by default)
- Use the `mouse wheel` to cycle through open windows

## Hidden settings
Your settings file is located at `~/.config/xfce4/panel/docklike-1.rc` (or something like that)

`dockSize=<int>` sets the minimum width/height (depending on orientation) of the dock regardless of the number of items open.


## Using CSS (new-theme branch)
The plugin now has some support for CSS to modifiy the appearance of the dock. You can set the indicator style to none to use only CSS. 

Here's an example theme:
```css
/* 
  THIS IS ALL SUBJECT TO CHANGE

  Save this as: 
  ~/.config/xfce4-docklike-plugin/gtk.css (restart xfce4-panel)

  These variables are set at runtime based on the current GTK theme:
  @menu_bgcolor  
  @menu_item_color
  @menu_item_color_hover
  @menu_item_bgcolor_hover

  CSS selectors created by the plugin:
  #docklike-plugin
  .group
  .open_group
  .active_group
  .menu
  .menu_item
  .active_menu_item

  See for more details:
  https://developer.gnome.org/gtk3/stable/chap-css-overview.html
  https://developer.gnome.org/gtk3/stable/chap-css-properties.html
*/

/* These define how the individual dock items are styled */
.group {
  border-left: 1px solid grey;
}
.open_group {
  border-left: 4px solid teal;
}
.active_group {
  border-left: 4px solid salmon;
}

/* These define how the individual menu items are styled */
.active_menu_item {
  background-color: darkmagenta;
}
.active_menu_item label {
  color: white;
}

/* How the drop target is highlighted */
.drop_target {
  box-shadow: inset 4px 0px 0px 0px darkviolet;
}

/* An undecorated window with the current GTK theme's menu background color set */
.menu {
  margin: 0;
  padding: 0;
  border: 0;
  background-color: @menu_bgcolor;
}
```