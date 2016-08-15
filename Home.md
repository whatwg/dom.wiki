Warning: this is no longer kept up-to-date.

# Custom Elements

Custom elements is a feature that, until recently, was developed as monkeypatches onto various specifications. To help implementers have a consolidated view of how custom elements change the DOM Standard, we have a few resources.

First, there is a [rendered HTML diff](http://services.w3.org/htmldiff?doc1=https%3A%2F%2Fraw.githubusercontent.com%2Fwhatwg%2Fdom%2Fcd643f8d142717580a9a913fa1fb63a27eb231de%2Fdom.html&doc2=https%3A%2F%2Fraw.githubusercontent.com%2Fwhatwg%2Fdom%2Fcustom-elements%2Fdom.html) containing all the changes related to custom elements.

Second, we provide this listing of affected sections:

- [Mutation algorithms](https://dom.spec.whatwg.org/#mutation-algorithms): in particular insert and remove
- The [clone](https://dom.spec.whatwg.org/#concept-node-clone) algorithm, to handle elements specifically
- [Interface `Document`](https://dom.spec.whatwg.org/#dom-document-createelement):
  - the `createElement` and `createElementNS` IDL definitions and algorithms, and the addition of the `ElementCreationOptions` dictionary.
  - Modifications to the [adopt](https://dom.spec.whatwg.org/#concept-node-adopt) algorithm
- [Interface `Element`](https://dom.spec.whatwg.org/#element):
  - The "custom element state" concept and related definitions
  - The "create an element" algorithm
  - Modifications to changing, appending, removing, and replacing attributes.
  - The [`attachShadow()` method](https://dom.spec.whatwg.org/#dom-element-attachshadow) has a provision for custom elements
- [Interface `DOMImplementation`](https://dom.spec.whatwg.org/#interface-domimplementation):
  - The [`createHTMLDocument()` method](https://dom.spec.whatwg.org/#dom-domimplementation-createhtmldocument) uses "create an element"
- All throughout the spec: `[CEReactions]` extended attributes are now present