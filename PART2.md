# The anatomy of a CSS selector

***The CSS selector*** represents a particular pattern of element or elements in a tree structure. The term "selector" can refer to a simple selector, a compound selector, or a complex selector. Here's a brief tutorial about it's structure.

![CSS code](https://images.unsplash.com/photo-1523437113738-bbd3cc89fb19?q=80&w=1171&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D)


## 1. Simple Selector

Is a selector with a single component, such as a single type selector, attribute selector, or pseudo-class, that's not used in combination with or contains any other selector component or combinator.

> Any selector that contains a single basic selector, attribute selector, pseudo-class, or pseudo-element selector is a simple selector.

***Example***: 

```css 
#myId {
}

[pattern*="\d"] {
}
```


## 2. Compound Selector

A **compound selector** is a sequence of simple selectors that are not separated by a combinator. A compound selector represents a set of simultaneous conditions on a single element.

***Example***:

```css
a#selected {
}

[type="checkbox"]:checked:focus {
}
```

>The [type selector](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/Type_selectors) must come first in the sequence of selectors. Only one type selector or universal selector is allowed in the sequence.

## 3. Complex Selector

A complex selector is a sequence of one or more simple and/or compound selectors that are separated by combinators, including the white space descendant combinator.

A complex selector represents a set of simultaneous conditions on a set of elements.

***Example***: 
```css
a#selected > .icon {
}

.box h2 + p {
}
```

For more information on CSS selectors and all the different variations (***selector lists, relative selectors and more***), check out the following documentation [CSS Selector @ MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Selectors/Selector_structure)


