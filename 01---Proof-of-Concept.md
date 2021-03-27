# Initial Tests

Before starting any actual development, I created many barebones test pages, to be sure that I had understood how parallax works. Here are the polished versions of these tests:
<dl>
  <dt>
    <a href="https://lexogram.com/parallax/tests/poc.html">
     Proof of Concept
    </a>
   </dt>
  <dd>
    Minimal HTML and CSS to create a parallax effect
  </dd>
  <dt>
    <a href="https://lexogram.com/parallax/tests/model.html">
     Model
    </a>
   </dt>
  <dd>
    Creates:
    <ul>
      <li>A parent &lt;main&gt; element with the CSS rules <code>{ ...; perspective: 100px;perspective-origin: 49.5% 44.4%; }</code></li>
      <li>A child &lt;div&gt; 1.5x as wide as it is high, with a 3x2 squares, to show what is being scrolled</li>
      <li>A series of elements with progressively greater values for <code>translateZ()</code></li>
    </ul>
    Note that the <code>perspective-origin</code> is <em>not</em> centred at <code>50% 50%</code>. See below.
  </dd>
  <dt>
    <a href="https://lexogram.com/parallax/tests/poc.html">
     Scaled Model
    </a>
   </dt>
  <dd>
    As above, but the <code>transform</code> rules for the child elements also contain a <code>scale</code> factor, so that all elements appear (more or less) the same size after their translation. However, the value of <code>perspective-origin</code> is <em>not</em> centred at <code>50% 50%</code>. The precise values chosen place all the children on top of each othor (as near as is possible). For Firefox, the rule...<pre>
@supports (-moz-appearance:none) {
  div.three-d {
    bottom: 49.3%; /* instead of 50% */
  }
}
</pre>...corrects the placement of the layers.
  </dd>
  <dt>
    <a href="https://lexogram.com/parallax/tests/widths.html">
     Demo of Optimal Widths for <code>scrollWidth</code> in Different Browsers
    </a>
   </dt>
  <dd>
    As described below, Chrome and Firefox use different strategies to calculate the <code>scrollWidth</code> of the parent element. This demo uses value selected by trial and error to give a consistent cross-browser experience.
  </dd>
</dl>

# Parallax in Different Browsers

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


