### Method ###
swapBuffers &mdash; swaps front and back framebuffer causing rendered image to be visible

### Specification ###
```
void swapBuffers(int winId);
```

### Parameters ###
*winId*
* here

### Example ###
```
glow *gl = new glow();
...
gl->swapBuffers(win);
```