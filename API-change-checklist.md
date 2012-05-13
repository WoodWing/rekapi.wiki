As per [issue #9](https://github.com/jeremyckahn/rekapi/issues/9), the API is going to undergo significant changes before meeting [1.0 requirements](https://github.com/jeremyckahn/rekapi/wiki/1.0-Roadmap).  This page serves as a high-level informal checklist.

  * Replace "stage" term in documentation with "context"
  * Convert `Kapi.Actor` into a context-agnostic base class
  * Create DOM and Canvas extensions that provide their respective `Kapi.Actor` subclasses and rendering contexts
  * Remove canvas/context requirement from `Kapi` constructor; make it optional
  * Move the `canvas_` methods from the core to the Canvas extension

Canvas API changes

  * Canvas context and parameters are inherited from `Kapi` instance's, but can be overridden in the `Kapi.CanvasActor` constructor call
  