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

#### index.jsx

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

There are a few important things to notice here:

  * Don't extend the default React.Component, instead extend '../../component' which has some helping functions for your element
  * Import the configuration files and define them as static variables in the element class
  * In the render function you always need to wrap your component in an Element tag, this will handle the hovering actions, select and other actions from the page builder. This has some required props, which are:
    * **htmlTag** - the html tag to create around your element, usually a div
    * **info** - always pass this.props here, it'll be used to process data which comes from the page builder
    * **settings** - pass the element configuration settings

This should be pretty straightforward if you're familiar with React, now let's see what goes into the configuration files.

#### settings.js

Starting from the settings.js file. In this file you'll configure some rules for your element and information about it. Here's an example:

~~~javascript
export default {
  icon: {
    class: 'material-icons',
    content: 'view_column'
  },
  category: 'structure',
  drop: {
    orientation: 'horizontal',
    selectionChildren: 'column',
    accepts: 'Column',
    customDropArea: true
  },
  drag: {}
};
~~~

There are only 4 properties you need to set:

* **icon** - small visual representation of your element
* **category** - used to categorize the element, it can be anything, but usually use one of the following 'structure', 'content', 'media' or 'form'
* **drop** - This can be an object if your element accepts other elements inside, or false if not. When it is an object you can define the following:
  * **orientation** - ("horizontal" or "vertical") this defines if the elements inside are placed horizontally or vertically. Default: "vertical"
  * **accepts** - specifies which elements are accepted to be dragged into the component. Ex. Columns element can only accept Column element so we set accepts = 'Column'
  * **rejects** - specifies which elements are not allowed to be dragged into your element
  * **customDropArea** - (true or false) usually the Element tag in your render function automatically makes the drop area, by setting this to true, you can create it where you want in your element by calling this.renderContent() in your render function
* **drag** - An object where you configure the element drag. You have the following optional values:
  * **droppableOn** - specifies which elements your element can be dragged into

#### props-schema.js

This is where you set your element options. These will appear in the settings tab on the page builder. Here's an example:

~~~javascript
import {Types} from '../../../data-types';

export default [
  {
    label: 'Background color',
    type: Types.Color,
    id: 'color'
  },
  {
    label: 'Image',
    type: Types.Image,
    id: 'image'
  }
]
~~~

You have to export an array of options, here we're including an option to change the background color and an image. You can see a full list of option types [here](https://github.com/relax/relax/wiki/Option-types), it's all explained in more detail there. The most important part for this section is the id key in each option. This is the key where the prop value will come in your element props. In this case in your element you'd receive a this.props.color and this.props.image values.

#### classes.js

In this file you create your element static styles, basically css but in a json format commonly named jss :-)

Here's an example:

~~~javascript
import jss from '../../../helpers/stylesheet';

export default jss.createRules({
  holder: {
    textAlign: 'center',
    backgroundColor: '#333333',
    borderRadius: '3px 3px 3px 3px'
  },
  text: {
    fontSize: '12px'
  }
});
~~~

This will be converted to namespaced css and be put into a style tag along with the other css. You don't have to worry about naming at all. jss.createRules returns an object being the keys the ones you've defined for your styles and the values the namespaced class string. So in your component render you can use it like this:

~~~javascript
render () {
  return (
    <Element htmlTag='div' info={this.props} settings={settings} className={classes.holder}>
      <div className={classes.text}>My element</div>
    </Element>
  );
}
~~~

Easy :smile: 

#### style.js

In this file you'll define your element's style. A style is nothing more than a reusable set of options, which the end user can create and reuse in other elements of the same type.

Here's an example of a style configuration:

~~~javascript
import {Types} from '../../../data-types';

export default {
  type: 'my-element-style',
  options: [
    {
      label: 'Text alignment',
      type: Types.Select,
      id: 'alignment',
      props: {
        labels: ['Left', 'Center', 'Right'],
        values: ['left', 'center', 'right']
      }
    },
    {
      label: 'Font size',
      type: Types.Pixels,
      id: 'size'
    }
  ],
  defaults: {
    alignment: 'left',
    size: 10
  },
  rules: (props) => {
    return {
      text: {
        fontSize: props.size,
        textAlign: props.alignment
      }
    };
  }
};
~~~

So what's going on here. To define a style we have to specify which options we want for it, the defaults for them and finally use those options to generate a jss object. So in this file we have an object with the keys:

* **type** - Identification of the style
* **options** - An array of options to display, such as with the props schema you can see the full options list [here](https://github.com/relax/relax/wiki/Option-types)
* **defaults** - For each option you create in options you need to specify a default in this object
* **rules** - Here you have to define a function which receives the result of the input options you've defined as an argument, and use them to return a valid jss object, as explained in the classes.js it is basically css in a javascript format

Pretty easy right? Now what's missing is applying the generated classes to the element itself, so following the above examples, you'd have:

~~~javascript
render () {
  const classMap = this.props.styleClassMap || {};
  return (
    <Element htmlTag='div' info={this.props} settings={settings} className={classes.holder}>
      <div className={cx(classes.text, classMap.text)}>My element</div>
    </Element>
  );
}
~~~

When you define a style for an element, this element will receive a styleClassMap prop which is a class map for the generated css class, so you just simply access the text style you created in your style jss with this.props.styleClassMap.text :smiley: 