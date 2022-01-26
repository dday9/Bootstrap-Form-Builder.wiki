## formBuilder
The entire purpose of the library is to dynamically build forms on the fly by passing a JSON object. The library lives in the variable name `formBuilder` and there are several methods in this object:
* buildForm
* buildDatalist
* buildFieldset
* buildInput
* buildLabel
* buildOption
* buildSelect
* isValidFormAttribute
* isValidInputAttribute

Each method is publicly exposed so that if you dynamically build a form and would like to dynamically build an input after the fact, you can call the respective method(s).

## JSON Interface
For quick reference, the JSON object that can be passed to the `formBuilder.buildForm` method can be defined as the following.
```lang-js
interface IForm {
  attributes?: IFormAttribute;
  fieldsets?: IFieldset[];
  submit?: (e) => void;
}

interface IFormAttribute {
  accept?: string;
  accept-charset?: string;
  accesskey?: string;
  action?: string;
  autocapitalize?: string;
  autocomplete?: string;
  autofocus?: string;
  class?: string;
  contenteditable?: string;
  context-menu?: string;
  dir?: string;
  draggable?: string;
  enctype?: string;
  enterkeyhint?: string;
  exportparts?: string;
  hidden?: string;
  id?: string;
  inputmode?: string;
  is?: string;
  itemid?: string;
  itemprop?: string;
  itemref?: string;
  itemscope?: string;
  itemtype?: string;
  lang?: string;
  method?: string;
  name?: string;
  nonce?: string;
  novalidate?: string;
  part?: string;
  rel?: string;
  slot?: string;
  spellcheck?: string;
  style?: string;
  tabindex?: string;
  target?: string;
  title?: string;
  translate?: string;
}

interface IFieldset {
  legend?: string;
  fields?: IField[] | ISelect[];
}

interface IField {
  attributes?: object[];
  datalist?: IDatalist;
  label?: string;
  type: 'checkbox' | 'color' | 'date' | 'datetime-local' | 'email' | 'file' | 'hidden' | 'month' | 'number' | 'password' | 'radio' | 'range' | 'search' | 'tel' | 'text' | 'time' | 'url' | 'week';
}

interface ISelect {
  attributes: object[]; // attributes must have an options property
  label?: string;
  type?: 'select';
}

interface IDatalist {
  id: string;
  values: string[];
}
```

## buildForm
The `formBuilder.buildForm` method is the main function behind the library. This will dynamically generate the DOM that represents the final representation of the desired form. While technically you can elect not to pass anything, a null value, or an empty object to the method the result would simply be a blank `<form />` element.

The way that this method works is by:
1. Create a `<form />` DOM element
2. Assign it's `id` to the result of the current value of `Date.getTime()`
3. Optionally bind to the submit event if a `submit` property is included
4. Optionally attempt to set the form attribute(s) if an `attributes` property is included
5. Optionally attempt to build the fieldset(s) if a `fieldsets` property is included

The `formBuilder.buildForm` method does not directly create any `<input />` or `<select />` DOM elements. This is because they will be created and stored in the resulting `<fieldset />` if one is included (see step 5).

The following is an example of a simple object to build a form using the `formBuilder.buildForm` method:
```lang-js
const dynamicForm = formBuilder.buildForm({
  sumbit: (e) => {
    alert('you clicked submit');
  },
  attributes: {
    enctype: 'application/x-www-form-urlencoded',
    method: 'post'
  },
  fieldsets: [
    {
      fields: [
        {
          attributes: {
            name: 'name',
            placeholder: 'Name'
          },
          label: 'Name'
        },
        {
          attributes: {
            name: 'email',
            placeholder: 'Email'
          },
          label: 'Email',
          type: 'email'
        }
      ]
    }
  ]
});
```

Fiddle: https://jsfiddle.net/xn6qzuhd/

## buildDatalist
The `formBuilder.buildDatalist` will create a `<datalist />` element which is used for elements with the optional `datalist` property. When using this method, a valid object must be passed to the with the following required properties:
* id - string
* values - string array

The way that this method works is by:
1. Validate that an argument was passed to the method
2. Validate that the argument is an object
3. Validate that the argument has an `id` and `values` property
4. Validate that the `values` property is an array
5. Create a `<datalist />` DOM element
6. Set the DOM element's id
7. Loop over the argument's values to:
  1. Create an `<option />` DOM element
  2. Set the value of the DOM element to the currently iterated value
  3. Append the DOM element to the `<datalist />` created in step 5

If you call the `formBuilder.buildForm` method with a fieldset that contains a field with the `datalist` property, this method will be called for you.

The following is an example of a simple object to build a form with an input that contains a datalist using the `formBuilder.buildForm` method:
```lang-js
const dynamicForm = formBuilder.buildForm({
  fieldsets: [
    {
      fields: [
        {
          attributes: {
            name: 'browser',
            placeholder: 'Browser'
          },
          datalist: {
            id: 'browser-type',
            values: [
              'Chrome',
              'Edge',
              'FireFox',
              'CTO'
            ]
          },
          label: 'Browser'
        }
      ]
    }
  ]
});
```

Fiddle: https://jsfiddle.net/a5uctoLp/

Alternatively, the following is an example of dynamically building the `<datalist />` element on the fly:
```lang-js
const datalist = formBuilder.buildDatalist({
  id: 'browser-type',
  values: [
    'Chrome',
    'Edge',
    'FireFox',
    'CTO'
  ]
});
```

Fiddle: https://jsfiddle.net/pey7ng5q/