A relax element is nothing else than a react component with a special configuration to be compatible with the page builder, it is super easy to create one if you already know React. We've made an easy json api to set an element's settings and style as we'll demonstrate in this page.

Every element follows the following file structure:

* ELEMENT_NAME (folder)
  * **index.jsx** - Starting point of the element
  * **settings.js** - File which holds some general configuration of your element
  * **props-schema.js** - Options array you want to appear in the page builder settings tab
  * **\*.jsx** (optional) - Additional jsx files you might want to import in index.jsx
  * **style.js** (optional) - Your element style
  * **classes.js** (optional) - Your element static styling

An element is, as you can conclude, encapsulated in a single folder.

Let's then start by the index.jsx, here we'll create our component wrapper and import its settings so that the page builder knows how to handle it. Here's an example:


~~~javascript
import React, {PropTypes} from 'react';

import classes from './classes';
import propsSchema from './props-schema';
import settings from './settings';
import style from './style';
import Component from '../../component';
import Element from '../../element';

export default class MyAwesomeRelaxElement extends Component {
  static propTypes = {}
  static defaultProps = {}

  static propsSchema = propsSchema
  static settings = settings
  static style = style

  render () {
    return (
      <Element htmlTag='div' info={this.props} settings={settings}>
        My element
      </Element>
    );
  }
}
~~~