### Constructor ###
`glow()`

### List of Methods ###
| Method                                                                               | Wiki Link                                      |
|--------------------------------------------------------------------------------------|------------------------------------------------|
| **Initialize**                                                                       | ---                                            |
| `initialize(profile, vmajor, vminor, flags)`                                         | [initialize](initialize)                       |
| **Window Management**                                                                | ---                                            |
| `createWindow(title, x, y, width, height, windowType)`                               | [createWindow](createWindow)                   |
| `disableFullscreen(winId)`                                                           | [disableFullscreen](disableFullscreen)         |
| `enableFullscreen(winId)`                                                            | [enableFullscreen](enableFullscreen)           |
| `setWindowGeometry(winId, x, y, width, height)`                                      | [setWindowGeometry](setWindowGeometry)         |
| `setWindowTitle(winId, title)`                                                       | [setWindowTitle](setWindowTitle)               |
| **Rendering**                                                                        | ---                                            |
| `requestRenderFrame(winId)`                                                          | [requestRenderFrame](requestRenderFrame)       |
| `setActiveWindow(winId)`                                                             | [setActiveWindow](setActiveWindow)             |
| `swapBuffers(winId)`                                                                 | [swapBuffers](swapBuffers)                     |
| **Control Flow**                                                                     | ---                                            |
| `cancelTimeout(winId, timeoutId)`                                                    | [cancelTimeout](cancelTimeout)                 |
| `idleFunction(winId, callback, data)`                                                | [idleFunction](idleFunction)                   |
| `renderFunction(winId, callback, data)`                                              | [renderFunction](renderFunction)               |
| `resizeFunction(winId, callback, data)`                                              | [resizeFunction](resizeFunction)               |
| `runLoop()`                                                                          | [runLoop](runLoop)                             |
| `setTimeout(winId, callback, wait, data)`                                            | [setTimeout](setTimeout)                       |
| **Interaction**                                                                      | ---                                            |
| `keyDownListener(winId, callback, data)`                                             | [keyDownListener](keyDownListener)             |
| `keyUpListener(winId, callback, data)`                                               | [keyUpListener](keyUpListener)                 |
| `mouseDownListener(winId, callback, data)`                                           | [mouseDownListener](mouseDownListener)         |
| `mouseMoveListener(winId, callback, data)`                                           | [mouseMoveListener](mouseMoveListener)         |
| `mouseUpListener(winId, callback, data)`                                             | [mouseUpListener](mouseUpListener)             |
| `scrollWheelListener(winId, callback, data)`                                         | [scrollWheelListener](scrollWheelListener)     |
| **Text Generation**                                                                  | ---                                            |
| `createFontFace(fontFile, size, facePtr)`                                            | [createFontFace](createFontFace)               |
| `destroyFontFace(facePtr)`                                                           | [destroyFontFace](destroyFontFace)             |
| `renderStringToTexture(face, utf8Text, col, flipY, width, height, baseline, pixels)` | [renderStringToTexture](renderStringToTexture) |
| `renderStringToTexture(face, utf8Text, flipY, width, height, baseline, pixels)`      | [renderStringToTexture](renderStringToTexture) |
| `setFontSize(face, size)`                                                            | [setFontSize](setFontSize)                     |
| **Auxiliary**                                                                      | ---                                            |
| `getGLVersions(glv, glslv)`                                                          | [getGLVersions](getGLVersions)                 |
