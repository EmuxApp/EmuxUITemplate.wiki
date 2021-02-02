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

# Footnotes
1. Is only visible on desktop.
2. Is only visible on mobile.
3. The `<icon>` for this button usually is formatted as `<icon class="flippable" aria-hidden="true">arrow_forward_ios</icon>` to represent forward navigation.
4. This element can be combined with a sibling element to produce an element which has the traits of the combined elements.