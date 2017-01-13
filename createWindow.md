### Method ###
createWindow &mdash; creates a new window with an OpenGL context

### Specification ###
```
int createWindow(std::string title,
                 int x,
                 int y,
                 unsigned int width,
                 unsigned int height,
                 unsigned int windowType);
```

### Parameters ###
*title*
* here

*x*
* here

*y*
* here

*width*
* here

*height*
* here

*windowType*
* here

### Example ###
```
glow *gl = new glow();
...
int win = gl->createWindow("My Window",
                           GLOW_CENTER_HORIZONTAL,
                           GLOW_CENTER_VERTICAL,
                           800,
                           640,
                           GLOW_WINDOW_BASE);
```