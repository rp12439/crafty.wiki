## Installation
1. Uninstall addon
1. Install addon
1. Check initial positioning
1. Check default settings
1. Check default Keybindings
1. Uninstall addon
1. Install addon with minion

## Front-End
1. Set default settings

### Watchlist
1. Move watchlist
1. Open stocklist with stocklist button / Close stocklist
1. Insert items in watchlists
1. Test if height is correct
1. Select different watchlists
1. Close watchlist with close button
1. Open watchlist with setting
1. Press reload and check in debug window if it was executed
1. Activate setting "different watchlist positions"
1. Choose positions for all watchlists
1. Switch though watchlists
1. ReloadUI but note active watchlist
1. Test if active watchlist is correct
1. Test watchlists positions
1. Switch setting back to off
1. Move Watchlists and check if position is fix
1. Set setting "same height for all"
1. Test if height is fixed for all
1. Add more Items / Test if scollbars appear
1. Test setting "height"
1. Test setting opacity
1. Delete an item
1. Undo the item
1. Delte an item
1. Switch to another watchlist
1. Undo the item

### Stocklist
1. Close stocklist with close button
1. Open stocklist with stocklist button in watchlist
1. Move watchlist and test anchored stocklist
1. Move stocklist and test anchored move back
1. Unanchor stocklist with anchor button
1. Move stocklist in another position
1. Reload UI
1. Open stocklist
1. Test if stocklist position is correct
1. Anchor stocklist with anchor button
1. Close/open watchlist
1. Check if stocklist is still hidden
1. Use Reloadbutton and check in log if action is executed

### Sorting
For watchlist and stocklist do
1. Test all 4 sortorders
1. Set sortorder name down
1. ReloadUI
1. Check if sortorder is still name down
1. Set sortorder amount down
1. ReloadUI
1. Check if sortorder is still amount down
1. Select sortorder name
1. Check if sortorder is up (default sortorder)
1. Select sortorder amount
1. Check if sortoder is up (default sortoder)

### Typeselect
1. Select every type and check if marker is set
1. Select type Jewelry
1. Reload UI
1. Open stocklist
1. Alchemy schould be selected now

## Autoupdate
1. Open watchlist and stocklist
1. Transfer item from craftbag to inventory
1. Check decreased amount in watchlist and stocklist
1. Transfer complete amount of an item
1. Item should be deleted from stocklist
1. Itemamount in watchlist must be set to 0
1. Retransfer item to craftbag
1. Check increased amount in watchlist and stocklist
1. Open mail with attachment
1. Take attachment
1. Check increased amount in watchlist and stocklist
1. Harvest item
1. Check increased amount in watchlist and stocklist
1. Buy item from craftingitem vendor
1. Check increased amount in watchlist and stocklist
1. Loot items from corpse
1. Check increased amount in watchlist and stocklist

## Guildvendor
1. Set settings to default
1. Go to guildvendor
1. Open Watchlist 2
1. Open guildvendor
1. Check that watchlist 2 is still shown
1. Close guildvendor
1. Check that watchlist 2 is still shown
1. Set setting open on guildvendor to on
1. Set setting guildvendor watchlist to 1
1. Open guildvendor
1. Check that watchlist switches from 2 to 1
1. Optional: postion watchlist 1 in suitable spot
1. Close guildvendor
1. Check that watchlist 1 switches to 2
1. Set setting close after guildvendor to on
1. Set setting guildvendor watchlist to 3
1. Open guildvendor
1. Check that watchlist switches to 3
1. Close guildvendor
1. Check that watchlist closes
1. Open watchlist with keybinding
1. Check that watchlist 2 (your last manually selected one) opens
1. Set setting close after guildvendor to off
1. Set guildvendor watchlist to 1
1. Set setting different watchlist positions to on
1. Set positions of watchlists
1. Reload ui
1. Open guildvendor and perform tests from above
1. Check if the positions of the watchlists are correct
1. Select watchlist 2
1. Close watchlist with close button
1. Open guildvendor
1. Check that watchlist 1 opens
1. Close guildvendor
1. Check that watchlist closes and watchlist does not show (because it was closed before manually)
1. Open watchlist with keybinding
1. Check that watchlist 2 opens

## Minimized mode
1. Set min mode for watchlist 1
1. Switch between watchlists with keybindings
1. Set min mode for watchlist 2
1. Reload ui
1. Switch between watchlists with keybindings

## Tooltips
1. Check format of tooltips for different itemtypes (left side)
1. Open Stocklist
1. Check position of tooltips in stocklist (left)
1. Check position of tooltips in watchlist (right)
1. Switch between watchlists
1. Check positions of tooltips
1. Undock stocklist
1. Check position of tooltips in watchlist (left)
1. Swtich between watchlists
1. Check positions

## Settings
1. Set defaults
1. ReloadUI
1. Check if defaults are saved
1. Set reverse default values
1. ReloadUI
1. Check if new values are saved (see below)
1. Set Open on guildvendor to off
1. Close after guildvendor must now be off and disabled
1. Guildvendor watchlist must be disabeld
1. Reverse this, Close after guildvendor stays off

> Defaults:
> * Show watchlist - ON
> * Open on guildvendor - OFF
> * Guildvendor watchlist - 1
> * Close after guildvendor - OFF
> * Autoheight watchlist - ON
> * Different watchlist positions - OFF
> * Background opacity - 0.5
> * Windowheight - 600
> * Enable tooltips - ON
> * Accountwide settings - OFF

## Keybindings
1. Test existing Keybindings
1. Set new bindings
1. Test new bindings

> Bindings:
> * Show/Hide Watchlist
> * Show Watchlist 1
> * Show Watchlist 2
> * Show Watchlist 3
> * Reload Stockamounts
> * Debugmode on/off

## Slashcommands

1. Test commands

> Commands:
> * /crafty - Toggle show/hide
> * /craftydb - Toggle debugmode on/off
> * /craftysettings - Open settings

## Debug
1. Disable debug messages
1. Check if all messages are gone
