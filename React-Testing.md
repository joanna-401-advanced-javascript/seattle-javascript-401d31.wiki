## Testing with Enzyme
### Shallow Rendering API
* Tests components as a unit
* Makes sure not to test child components
* Use: `import {shallow} from 'enzyme';`
* `shallow(arguments)`
   * Node - the node to render
   * Options - optional object, includes context, wrappingComponent, etc.
* Returns `ShallowWrapper` - wrapper instance around rendered output

### Static Rendering API
* Generates HTML from React tree
* Analyzes HTML structure
* Uses Cheerio library to parse and traverse HTML
* Use: `import {render} from 'enzyme';`
* `render(HTML)`

### Full Rendering API
* Use when testing components that interact with DOM or are wrapped in higher order components
* DOM must be available at global scope
* Tests can affect other tests if all using same DOM
* Can use `.unmount()` to clean up
* Use: `import {mount} from 'enzyme';`
* `mount(arguments)`
   * Node - the node to render
   * Options - optional object, includes context, attachTo, wrappingComponent, etc.
* Returns `ReactWrapper` - wrapper instance around rendered output