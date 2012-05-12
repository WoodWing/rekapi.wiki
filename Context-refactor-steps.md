As per [issue #9](https://github.com/jeremyckahn/rekapi/issues/9), the canvas context calls need to be moved out of `rekapi.core.js`.  An initial code audit reveals that this shouldn't be a particularly huge effort, but here are the steps involved:

  * Remove the call to `canvas_setContext` in the constructor, as well as the dimension setter calls.  The dimensions should be recorded on the `Kapi` instance as `_width` and `_height` (these will be passed as default values to `CanvasActors` in `addActor`).
  * Remove the call to `canvas_clear` in `stop`.  Instead, create a `beforeRender` event that contexts can bind to.
  * In `draw`, don't pull the context from the `Kapi` instance.  Get it from the `Actor`s that are being drawn.