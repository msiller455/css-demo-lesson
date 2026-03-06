# CSS and CSS Selectors Demo

A demo lesson that teaches what CSS is and it's role in front end development, and introduces how to use CSS selectors to target elements for styling.

#### Note: This lesson assumes prior knowledge of HTML fundamentals such as HTML elements, and class and id attributes.

## Intro to CSS

### What is CSS?

CSS is an acronym for **Cascading Stylesheet**. It is one of the three main parts of front end development, along with HTML and JavaScript. In front end development, HTML is used to define the content and structure of a webpage, and JavaScript is used to implement interactive behavior on the webpage. The role of CSS in front end development is to establish how the webpage visually appears on the screen for a user. This is done by writing sets of CSS **declarations** that modify visual properites of HTML elements on a corresponding webpage. A set of declarations that target a specific element or group of elements on webpage is referred to as a CSS **rule**.

#### An example CSS rule:

```css
h1 {
  color: green;
  font-size: 48px;
}
```

To breakdown the different parts of this CSS rule:

- `h1` - This part of the rule is known as the **selector**. The selector is used to target specific elements or groups of elements to style. In this case we are targeting all `h1` elements on the page.
- `{ ... }` - The opening and closing curly braces are used to define a **declaration block**, which is a set of declarations that will determine what kind of styling should be applied to the targeted element(s).
- `color: green;` / `font-size: 48px;` - Each of these lines is a **declaration**. Declarations consist of a **key** and **value** separated by a colon and always end with a semicolon.
  - The key determines which element property we intend to change. In this case we are changing the `color` and `font-size` of the targeted element(s).
  - The value determines _what we change the specified property to_. In this case, we are changing the text color to `green`, and the size of the font to `48px`.

### How Rules are Applied

CSS stylesheets often contain hundreds of different rules and declarations. The browser will apply each rule to the webpage starting from the top and _cascade_ down the list, applying each rule one at a time. If the browser runs into a rule that contradicts a rule defined higher up in the list, this lower rule will **overwrite** the previous rule. However, there are times where something called **specificity** (see [Further Study](#further-study)) will prevent a previous rule from being overwritten.

### How is CSS used?

To apply CSS to a page, an existing CSS file (a file that uses`.css` extension) needs to be linked to an HTML document. In the `<head>` element of the HTML, you'll need to use a `<link>` element with a provided filepath to your CSS file like so:

```html
<head>
  <title>CSS Demo</title>
  <link rel="stylesheet" href="styles.css" />
</head>
```

From there, you can begin writing CSS rules to change how your webpage looks.

#### A quick rule to test if your CSS is properly linked:

```css
body {
  background-color: red;
}
```

## CSS Selectors

In order to properly style a webpage, it's vital to understand the many different ways we can select an element or group of elements in our HTML for styling. To do that, we use CSS selectors. Here are some of the more common selector examples:

### Type Selector

The **type selector** selects elements by _element type_, meaning you can use it to select all elements by their tag name in the HTML document.

#### A type selector that targets all paragraph elements and changes their color:

```css
p {
  color: blue;
}
```

#### A type selector that targets all h3 elements and changes their font weight:

```css
h3 {
  font-weight: lighter;
}
```

### Class and ID selectors

HTML elements often use `class` and `id` attributes to better identify them for CSS styling:

```html
<div id="text-container">
  <span class="text">Hello World!</span>
  <span class="text">Goodbye World!</span>
  <p class="text">Hello again World!</p>
</div>
```

To select elements by class, we use the **class selector** denoted by a `.` before the name of the class:

```css
.text {
  color: orange;
}
```

To select an element by ID, we use the **ID selector** denoted by a `#` symbol before the name of the ID:

```css
#text-container {
  height: 200px;
  width: 200px;
}
```

Class and ID selectors can be combined with type selectors to become even more specific:

```css
span.text {
  color: purple;
}
```

This rule will only target `span` elements with 'text' class. The `p` element with a 'text' class will not be targeted.

### Grouping Selectors Together

Different CSS selectors can be grouped together in order to apply one set of rules to different groups of elements on the page. This is achieved by separating the selectors for a given declaration with commas (`,`):

```css
p,
h1,
h2,
h3 {
  background-color: yellow;
}
```

This selector will change the background color for all `p`, `h1`, `h2`, and `h3` elements.

## Further Study

### CSS Properties

Understanding exactly which properties of elements you can change is important, and there happen to be hundreds of different elements available to modify. Typically, developers learn different CSS properties on a "need to know" basis. A handy reference to the many different properties out there can be found in the **[MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties)**.

### Specificity

CSS Specificity is a pattern that browsers use to determine which CSS rules take precedence over other conflicting rules when being applied to the webpage. The pattern used to score the specificity of a rule can be found **[here in the MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascade/Specificity)**.

### Combinators

CSS Selectors can be further composed using **combinators**. Combinators help to define more specific relationships between selectors that can reference an element's nested location in the DOM. A list of combinators can be found [here in the MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/Combinators).
