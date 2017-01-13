### Method ###
initialize &mdash; initializes GLOW and specifies the desired OpenGL context version

### Specification ###
```
void initialize(unsigned int profile,
                unsigned int vmajor,
                unsigned int vminor,
                unsigned int flags);
```

### Parameters ###
*profile*
* here

*vmajor*
* here

*vminor*
* here

*flags*
* here

### Example ###
```
glow *gl = new glow();
...
gl->initialize(GLOW_OPENGL_LEGACY, 0, 0, GLOW_FLAGS_NONE);
//gl->initialize(GLOW_OPENGL_CORE, 3, 2, GLOW_FLAGS_NONE);
```