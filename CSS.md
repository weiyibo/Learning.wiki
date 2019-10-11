## family-font
`p {family-font: monospace, Helvetica} `
* When 'monospace' does not work, the 'Helvetica' will be default

## Selector
### Element Selector
`h1 {color: red;}`
### Grouping Selector
`h2, p {color: gray;}`
> h2 & p will apply the gray color
### The universal selector
`* {color: red;}`
> This declaration is equivalent to a grouped selector that lists every single element contained within the document.
### Attribute Selectors
`h1[class] {color: silver;} -- <h1 class="hoopla">Hello</h1>`
> Select all h1 elements that have a class attribute with any value 

`a[href][title] {font-weight: bold;} -- <a href="http://www.w3.org/" title="W3C Home">W3C</a>`
> any HTML hyperlink that has both an href and a title attribute

`a[href="http://www.w3.org/"][title="W3C Home"] {font-size: 200%;} -- <a href="http://www.w3.org/" title="W3C Home">W3C</a>`
> any HTML hyperlink that has both an href with a value of http://www.w3.org/ and a title attribute with a value of W3C Home

### Selection Based on Partial Attribute Values
`span[class~="barren"] {font-style: italic;} -- <span class="barren rocky">Mercury</span>`
> Selects span element with an attribute class whose value contains the barren a space-separated list of words.

`span[class*="cloud"] {font-style: italic;} -- <span class="cloudy barren">Venus</span>`
> Selects span element with an attribute class whose value contains the substring cloud

`a[href^="https:"] {font-weight: bold;} -- <a href="http://www.w3.org/" title="W3C Home">W3C</a>`
> Selects a element with an attribute href whose value begins with https:

`a[href$=".pdf"] {font-weight: bold;} <a href="w3c.pdf" title="W3C Home">W3C</a>`
> Selects a element with an attribute href whose value ends with .pdf

`
*[lang|="en"] {color: white;} -- <h1 lang="en">Hello!</h1> / <p lang="en-us">Greetings!</p>
`
> Selects any element with an attribute lang whose value starts with en followed by a dash (U+002D) or whose value is exactly equal to en (en / en-)

### The Case Insensitivity Identifier
`a[href$='.PDF' i] {color: white;} -- <a href="w3c.pdf" title="W3C Home">W3C</a> / <a href="w3c.pDf" title="W3C Home">W3C</a>`
> Selects a element with an attribute href whose value ends with .pdf / .Pdf / pDf ...

### Descendant Selectors
`h1 em {color: gray;} -- <h1><em>Hello</em> </h1>` 
> Every em element found within an h1

### Selecting Children
`h1 > strong {color: red;} -- <h1>This is <strong>very</strong> important.</h1> ` 
> Selects any strong element that is a direct child of an h1 element.<br/> 
_**NOT**_ `<h1>This is <em>really <strong>very</strong></em> important.</h1>`

### Selecting Adjacent Sibling Elements
```
   div + p {color: red;}
   <div>
     <h2>My name is Donald</h2>
     <p>I live in Duckburg.</p>
     <p> test</p> 
   </div>
   <p>My best friend is Mickey.</p>
   <p>I will not be styled.</p>
```
> Selects all p element that are placed immediately after div element <br/>
  (so `<p>My best friend is Mickey.</p>` will change to red)

### Selecting Following Siblings
```
p ~ ul {
  background: red;
}
<div>
  <ul>
    <li>Coffee</li>
    <li>Tea</li>
    <li>Milk</li>
  </ul>

  <p>The first paragraph.</p>
  <ul>
    <li>Coffee</li>
    <li>Tea</li>
    <li>Milk</li>
  </ul>

  <h2>Another list</h2>
  <ul>
    <li>Coffee</li>
    <li>Tea</li>
    <li>Milk</li>
  </ul>
</div>
```
> Set a background color for all ul elements that are preceded by a p element with the same parent <br/>
The last two ul change the color. The last ul after p & they have same div parent

### Pseudo-Class Selector
`:root {border: 10px dotted gray;}`
> Select the root element of document, in HTML it is always html tag

```
p:empty {display: none;} 
<p></p>
<p> </p>
<p>
</p>
<p><!—-a comment--></p>
```
> Select any p tag that has no children of any kind, including text nodes, which covers both text and whitespace.(so only the first and the last p selected)

```
img:only-child {border: 1px solid black;}
<div><p>This is a paragraph.</p></div>
```
> Select p which is the only element in its parent

```
a[href] img:only-of-type {border: 5px solid black;}
<a href="http://w3.org/"><b>•</b><img src="w3.png" alt="W3C"></a>
```
> :only-of-type will match any element that is the only of its type among all its siblings 

## Specificity and the Cascade
In fact, it’s possible that the same element could be selected by two or more rules, each with its own selector.For every rule, the user agent evaluates the specificity of the selector and attaches it to each declaration in the rule. When an element has two or more conflicting property declarations, the one with the highest specificity will win out.


Selector | Add Values
------------ | -------------
inline style | 1,0,0,0
ID attribute `#id{}` | 0,1,0,0
Class attribute `.class{}`, attribute selection `a[title]{}`, pseudo-class `a:hover{}` | 0,0,1,0
element selection `p{}`, pseudo-element `p::first-line {}` | 0,0,0,1
Combinators and the universal selector | do not contribute anything to the specificity
!important | has the highest value

```
ul#nav li.active a {}
``` 
Selector | Group | Add Values
------------ | ------------- | ------------- 
#nav | ID selector | 0,1,0,0
.active | Class selector | 0,0,1,0
ul, li, a | element selector | 0,0,0,3
Total | | 0,1,1,3

`#footer *:not(nav) li`

Selector | Group | Add Values
------------ | ------------- | ------------- 
#footer | ID selector | 0,1,0,0
*, not |  | no value
nav, li | element selector | 0,0,0,2
Total | | 0,1,0,2