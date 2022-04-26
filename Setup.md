## Adding your own languages

If you want to add your own languages just go into the VSCode devtools (Help -> Toggle Developer Tools)
and filter for "FileBG" in the console.

When switching tab to the filetype tab you want to add there should appear the message "Switched to tab with mode xxx"
The "xxx" is what the filetype is named in vscode


https://user-images.githubusercontent.com/71931749/133821798-b3f42d13-9f4b-4648-8757-0d9f0711d685.mp4


Example:
> "Switched to tab with mode css"
> 
```javascript
FileBG.config = {
    default: "https://images.alphacoders.com/985/thumb-1920-985802.png",
    plaintext: "https://img5.goodfon.com/wallpaper/nbig/2/28/tsvety-buket-bloknot-1.jpg",
    javascript: "https://www.wallpapertip.com/wmimgs/83-838172_programming-javascript.jpg",
    json: "https://wallpaperaccess.com/full/1555147.png",
    jsonc: "https://wallpaperaccess.com/full/1555147.png",
    html: "https://wallpaperaccess.com/full/4868336.jpg",
    css: "https://p4.wallpaperbetter.com/wallpaper/285/806/562/css-css3-wallpaper-preview.jpg" // insert this with your image
    <your language>: "<your wallpaper>"
}
```

After configuring reload the JS again. (<kbd>Ctrl</kbd>+<kbd>P</kbd> -> Reload Custom CSS and JS, click Restart)

## Options for covering only part of your background:

 - You can only cover your editor area now, for example
 - available modes: fullscreen, fullscreen_notitle, editor, editor_extended, panel, sidebar, sidebar_extended

```javascript
// available modes: fullscreen, fullscreen_notitle, editor, editor_extended, panel, sidebar, sidebar_extended
FileBG.mode = "fullscreen_notitle";
```

You can choose one of the modes.