When creating an element you're given the ability to create an options list in some places, these options follow a set of rules and are then rendered into actual ui which handle user input. Usually an option is made with the following structure:

~~~javascript
{
  label: 'Label'
  type: 'OPTION_TYPE',
  id: 'OPTION_ID',
  props: {...optional},
  unlocks: ...optional
}
~~~

Explaining each one with more detail:

* **label** (String optional) - the option label, can be anything you want
* **type** (String required) - the option type, you have a list of valid option types which we'll list next
* **id** (String required) - the option id, this is used to save the option and for you to access it
* **props** (Object optinal) - some option types allow some extra props to define some of its aspects
* **unlocks** (Object||Array optional) - some option types allow you to define further options which are unlocked when the option is of a certain value

As said above you have a strict list of option types and some accept extra props, so here's a detailed list of every option type you can use:


Option type   | Description       | Output        | Extra props   | Unlocks 
------------- | ----------------- | ------------- | ------------- | -------------
String        | text input        | String        | none          | -
Number        | number input      | Number        | none          | -
Pixels        | number input      | Number        | none          | -
Percentage    | number input      | Number        | none          | -
Padding       | padding input     | String        | none          | -
Margin        | margin input      | String        | none          | -
Boolean       | checkbox          | Boolean       | none          | -
Color         | color input       | Object        | none          | -
Image         | image picker      | String (id)   | none          | -
Audio         | audio picker      | String (id)   | none          | -
Select        | combobox          | String        | none          | -
MenuPicker    | menu id picker    | String (id)   | none          | -
SchemaPicker  | schema id picker  | String (id)   | none          | -
PagePicker    | page id picker    | String (id)   | none          | -
Font          | font picker       | Object        | none          | -
Icon          | icon picker       | Object        | none          | -
Corners       | round corners     | String        | none          | -
Border        | border picker     | Object        | none          | -
LineStyle     | line style picker | String        | none          | -
Optional      | optional checkbox | Boolean       | none          | -
Section       | section options   | none          | none          | -
Filters       | filters picker    | Array         | none          | -
Sorts         | sorts picker      | Array         | none          | -

