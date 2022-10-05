[github-i3/issues: disabling tile-drag on title discussion](https://github.com/i3/i3/issues/5155)  
[github-i3/issues: my title_click feature request](https://github.com/i3/i3/issues/5185)


https://i3wm.org/docs/userguide.html#mousebindings

- button1 = left
- button2 = middle (click scrollwheel)
- button3 = right
- button4 = scroll up
- button5 = scroll down
- button6 = scroll right
- button7 = scroll left
- button8 = "back" button
- button9 = "forward" button

```
bindsym [--release] [--border] [--whole-window] [--exclude-titlebar] [<Modifiers>+]button<n> command
```

### close windows by middleclicking titlebar

```
bindsym --release button2 kill
```

## dirt-hack: remap buttons to keys

```
set $map exec --no-startup-id exec xdotool key
bindsym --whole-window button8 $map BackSpace
bindsym --whole-window button9 $map F5
```


