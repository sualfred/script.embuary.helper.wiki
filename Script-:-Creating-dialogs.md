## Important ##
Special characters and commas in arguments can break the called function. To bypass this issue it's required to escape the provided informations by wrapping them into `'" "'`.

**Example**

* `..&argument='"foo, bar"'&...`
* `..&argument='" / "'&...`
* `..&argument='$ESCINFO[ListItem.Plot]'&...`
* `..&argument='$ESCVAR[MyPlot]'&...`

## Select dialog
Creates a select dialog with multiple supported actions per item. `||` is used as dividier if more than 1 action should be executed per item.

Up to 30 select items are supported.

**Example call**

```
<onclick>SetProperty(Dialog.1.Label,First element label)</onclick>
<onclick>SetProperty(Dialog.1.BuiltIn,Skin.String(Foo,bar)</onclick>
<onclick>SetProperty(Dialog.2.Label,Second element label)</onclick>
<onclick>SetProperty(Dialog.2.BuiltIn,ClearProperty(Foo,home)||SetProperty(Foo,bar,home)</onclick>
<onclick>RunScript(script.embuary.helper,action=createselect,header=This is my heading)</onclick>
```

## Textviewer
Opens the text viewer with custom content.

**Example call**

`RunScript(script.embuary.helper,action=textviewer,header=$LOCALIZE[24036],message='$ESCINFO[ListItem.AddonNews]')`

## OK dialog
Opens the OK dialog with custom content.

**Example call**

`RunScript(script.embuary.helper,action=dialogok,header=$LOCALIZE[24036],message='$ESCINFO[ListItem.AddonNews]')`

## Yes/No dialog
Opens the Yes/No dialog with custom actions. Multiple actions are possible if they are divided by `|`.

**Parameters**

* `yesaction=` = actions for the "Yes" button
* `noaction=` = actions for the "No" button

**Example call**

`RunScript(script.embuary.helper,action=dialogyesno,header=$LOCALIZE[31313],message=$LOCALIZE[31314][CR][CR]$LOCALIZE[31315],yesaction=action1|action2)`