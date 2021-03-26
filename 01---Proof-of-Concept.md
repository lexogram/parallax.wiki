# Parallax in different browsers

Parallax is created by:

1. Adding a `perspective` CSS rule to a parent element, such as `100px`
2. Adding a `transform` rule for the child elements, with a value of `translateZ(Npx)` where `N` is a number between 0 and the value of `perspective` for the parent. The `px` units are arbitrary, but for simplicity, you should use the same for both `perspective` and `translateZ`.

Chrome and Firefox treat parallax differently.

* **Treatment of negative values for `translateZ`**  
  - Chrome allows negative values for `translateZ`, and scrolls such elements more slowly than elements with `translateZ(0)`.
  - Firefox follows the WWW norms, and ignores negative values for `translateZ`. No parallax will occur for such elements.


* **Calculating the `scrollWidth` value for the parent element**
  - Chrome is in two minds about how parallax elements should affect `scrollWidth`. For values of `translateZ` less than a certain cut-off point, the width of an element has an exaggerated influence on `scrollWidth`. These elements must be shorter than the background, so they cannot reach the edge of the parent when the parent is fully scrolled. For values of `translateZ` greater than the cut-off point, the width of the child element has no effect on the `scrollWidth`, so its right end of a wide child can remain hidden when the parent element is fully scrolled.
  - The cut-off point for Chrome depends on:
    + The `y` value of the `perspective-origin` CSS rule for the parent
    + The height of the parent element
  - Firefox calculates the `scrollWidth` of the parent, so that the rightmost edge of the rightmost child element will coincide with the right edge of the parent at its maximum scroll.

See [this stackoverflow question](https://stackoverflow.com/questions/66605097) for more details of the `scrollWidth` issue.

[Here is a proof-of-concept demo](https://lexogram.com/parallax/) that shows how these issues can be solved for a given `y` value of the `perspective-origin` CSS rule for the parent. 

This demo uses JavaScript to do two things:
* Calculate the left edge and the width of each child &lt;div&gt;, so that they appear correctly at maximum scroll on all tested browsers
* Adjust the scale of the images relative to the height of the viewport, so that the whole scene maintains its aspect-ratio regardless of the width and height of the window.


