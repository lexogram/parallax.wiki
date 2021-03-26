# Parallax in different browsers

Parallax is created by:

1. Adding a `perspective` CSS rule to a parent element, such as `100px`
2. Adding a `transform` rule for the child elements, with a value of `translateZ(Npx)` where `N` is a number between 0 and the value of `perspective` for the parent. The `px` units are arbitrary, but for simplicity, you should use the same for both `perspective` and `translateZ`.

Chrome and Firefox treat parallax differently.

* **Treatment of negative values for `translateZ`**  
  - Chrome allows negative values for `translateZ`, and scrolls such elements more slowly than elements with `translateZ(0)`.
  - Firefox follows the WWW norms, and ignores negative values for `translateZ`. No parallax will occur for such elements.


* **Calculating the `scrollWidth` value for the parent element**
