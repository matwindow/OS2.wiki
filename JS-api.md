# Windows
## Create
```javascript
let mywindow=OS.window.new({})
//This script shows a new window in the Desktop and saves its id to the var
```
## Proproties
```javascript
mywindow.prop -> {}
//all the windows proproties
```
Example; Make the window invisible
```javascript
mywindow.prop.hidden=true
```
|Id|Input|Use|
|---|---|---|
|`hidden`|boolean|Use this to make the **window** *invisible*.|
|`no_touch`|boolean|Use this to make the **window** not lock the clicks for the desktop (if you use hidden this is recomended).|
|`titlebar.show`|boolean|Use this to make the **window** not have the titlebar (if you use hidden this is recomended).|
|`fullscreen`|boolean|Use this to make the **window** be *fullscreen*.|
## Functions
```javascript
mywindow.fun -> {}
//shows all functions
```
example; shows rect on screen
```javascript
mywindow.fun.draw.rect(mywindow.conner.lt+[10,-10],mywindow.conner.rb+[-10,10],OS.colors.rgba(255,255,255,1))
```
|Id|Input|Use|
|---|---|---|
