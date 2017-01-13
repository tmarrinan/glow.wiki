### Method ###
requestRenderFrame &mdash; request a repaint - will cause callback passed to `renderFunction` to be invoked

### Specification ###
```
void requestRenderFrame(int winId);
```

### Parameters ###
*winId*
* here

### Example ###
```
glow *gl = new glow();
...
gl->requestRenderFrame(win);
```