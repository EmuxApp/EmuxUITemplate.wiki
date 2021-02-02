# Elements
Here's a list of elements that are available in Emux UI:

| What is it? | What does it look like? | What's the HTML tag for it? | Where can it go? | CSS variants | Footnotes |
|-------------|-------------------------|-----------------------------|------------------|--------------|-----------|
| Sidebar | ![Docked on left](https://i.ibb.co/6gkbP6D/image.png) | `<div class="sidebar">` | `body` | | 1 |
| Top bar | ![Shows on mobile only](https://i.ibb.co/t8yKGkB/image.png) | `<nav>` | `main` | `.light, .dark, .red, .green, .blue` | 2 |
| Top bar button | ![Shows on mobile only](https://i.ibb.co/cwB3hNq/image.png) | `<button>` + `<icon aria-hidden="true">` and `<span>` inside | `nav` | | 2 |
| Screen | Whole screen excluding sidebar and bottom bar | `<main hidden id="screenId">` | `body` |
| Header | ![Below top bar](https://i.ibb.co/fQFtxYK/image.png) | `<header>` | `main` |
| Bottom bar | ![At bottom of screen](https://i.ibb.co/4Ng9tPK/image.png) | `<footer>` | `body` | | 2 |
| Bottom bar button | ![Inside bottom bar](https://i.ibb.co/f40y5TV/image.png) | `<a class="pageSelector" data-screen="screenId">` + `<icon aria-hidden="true">` and `<span>` inside | `footer` | `.selected` | 2 |
| Screen content | Whole screen excluding sidebar, top bar and bottom bar | `<div class="content">` | `main` |
| Button/input list | ![Contains buttons or inputs](https://i.ibb.co/KGVcqhL/image.png) | `<section class="options">` | `div.content` |
| Button inside list | ![Is child of button/input list](https://i.ibb.co/PY3jbHt/image.png) | `<button>` | `section.options` |
| Button inside list with indicator | ![Usually for navigation](https://i.ibb.co/FhbZzSq/image.png) | `<button>` + `<span>` and `<icon aria-hidden="true">` inside | `section.options` | | 3, 4 |
| Button inside list with state | ![Usually contains a value](https://i.ibb.co/ZmtZDWG/image.png) | `<button>` + `<span>` and `<span>` inside (second `<span>` containing state) | `section.options` | | 4 |
| Cards | ![They scroll horizontally](https://i.ibb.co/VN32jKt/image.png) | `<section class="cards">` | `div.content` |
| Card | ![Is child of cards](https://i.ibb.co/jLp5qHc/image.png) | `<div class="card">` + `<h2>` and `<p>` inside | `section.cards` | `.more` |
| Breadcrumbs | ![Contains multiple hierarchical links](https://i.ibb.co/6mfCdT1/image.png) | `<section class="breadcrumbs">` + `<ul>` inside | `div.content` |
| Breadcrumb | ![Is a child of breadcrumbs](https://i.ibb.co/Fzyf1R3/image.png) | `<ul>` + `<li>` inside, with `<a>` inside `<li>` and `<icon aria-hidden="true">` inside `<ul>` | `section.breadcrumbs ul` | `.important` on `a` |
| Option header | ![Comes before list options](https://i.ibb.co/jvjYFZF/image.png) | `<h2 class="optionHeader">` | `div.content` |
| Option paragraph | ![May come after option header](https://i.ibb.co/7vDBZD6/image.png) | `<p class="optionParagraph">` | `div.content` |
| Link | ![Underlined part](https://i.ibb.co/Mf0tLXs/image.png) | `<a>` | `div.content, p.optionParagraph` | `.implied, buttonLike` |
| Button row | ![Contains buttons](https://i.ibb.co/RcLwHDY/image.png) | `<div class="buttonRow">` | `div.content` |
| Button | ![For use outside of lists or in a row](https://i.ibb.co/Z80YcZM/image.png) | `<button>` | `div.content` | `:disabled, .light, .dark, .red, .green, .blue, .secret, .fillWidth, .bottom` |
| Dropdown input | ![Can present multiple options](https://i.ibb.co/tJSypSx/image.png) | `<select>` + multiple `<option>` elements inside | `div.content, label` |
| Text/data input | ![Can contain arbitrary text](https://i.ibb.co/KGKFxn9/image.png) | `<input>` | `div.content, label` |
| Label | ![Contains an input](https://i.ibb.co/0tH864d/image.png) | `<label>` + `<span>` and either `<select>` or `<input>` inside | `div.content` |
| Progress bar | ![Indicates loading of content](https://i.ibb.co/hXP54M6/image.png) | `<progress min="0" max="100" value="60">` | `div.content` |
| Image | ![Should have alt text](https://i.ibb.co/3Wnqk4W/image.png) | `<img src="image.png" alt="Description of image" />` | `div.content` |

## Footnotes
1. Is only visible on desktop.
2. Is only visible on mobile.
3. The `<icon>` for this button usually is formatted as `<icon class="flippable" aria-hidden="true">arrow_forward_ios</icon>` to represent forward navigation.
4. This element can be combined with a sibling element to produce an element which has the traits of the combined elements.

# Lesser-used, standard elements
* `<li>`
* `<pre>`
* `<iframe>` (adding `.content` as a class will make iframe fill screen)
* `<table>`

# Helper classes
* `.start`: Aligns text to start of paragraph (left in LTR languages)
* `.center`: Aligns text to center of paragraph
* `.end`: Aligns text to end of paragraph (right in LTR languages)
* `.flippable`: Indicates that an icon or image should be flipped when the text direction is set to RTL
* `.desktop`: Only show element and its children on desktop
* `.mobile`: Only show element and its children on mobile
* `.spacer`: Adds vertical space between adjacent elements