# Why doesn't the relative link (`../`) work?

Make sure the webroot of the server is the same as the root directory of your project. To find the webroot of the server, run 
```vim
:checkhealth livepreview
```
The result is shown in the section **Server and process** of the checkhealth buffer.

Also, don't set `dynamic_root` to `true` when unnecessary. To check it, run 
```vim
:lua print(require('livepreview`).config.dynamic_root)
```