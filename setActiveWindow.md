### Method ###
setActiveWindow &mdash; causes OpenGL commands to be sent to context owned by the specified window

### Specification ###
```
void setActiveWindow(int winId);
```

### Parameters ###
*winId*
* here

### Example ###
```
glow *gl = new glow();
...
gl->setActiveWindow(win);
```