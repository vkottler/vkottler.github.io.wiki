* "document" params / config
* choose a "primitive" / element as top level
* specify include path(s)
* have a way to set variables (e.g. templating, math / ratio relationships)
* colors / themes? (config?)
* schemas!
* including can provide params / attributes (e.g. primitives can be like "functions")
  * maybe these should be global / inherited instead
  * probably want both
* allow user to specify a "open preview" command

* can output a primitive using default manifest params
  * default color scheme
* regular manifests override defaults, only "primitive" is required (what thing to make into SVG)
* manifests specify a 0 to 1.0 ratio for canvas size to includes
* primitives can only be canvas-relative dimensions
* any param / arg used in a primitive becomes globally required
  * can't assign variables twice
* files picked up by includes become primitive keys
* include requires coordinates plus canvas ratio, involves calling key like a function
* figure out how to handle raw / primitive SVG (built-in functions / default includes?)
* svg reference: https://developer.mozilla.org/en-US/docs/Web/SVG/Element