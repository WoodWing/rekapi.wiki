As per [issue #9](https://github.com/jeremyckahn/rekapi/issues/9), the API is going to undergo significant changes before meeting [1.0 requirements](https://github.com/jeremyckahn/rekapi/wiki/1.0-Roadmap).  This page serves as a high-level informal checklist.

  * Convert `Kapi.Actor` into a non-rendering superclass, create `Kapi.DOMActor` and `Kapi.CanvasActor` subclasses
  * Create DOM and Canvas extensions that provide their respective `Kapi.Actor` subclasses and rendering contexts
  * Remove canvas/context requirement from `Kapi` constructor; make it optional