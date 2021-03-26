# 

Commit [3a16eda5](https://github.com/lexogram/parallax/commit/3a16eda598b498542f45a02462dd31ce9401b88d) demonstrates a barebones React version, where the App component:

* Calculates the height and aspect-ratio of the viewport when this resizes
* Generates a series of layers at regular `translateZ` intervals

The Layer components:

* Calculate their optimal left and width values
* Display a custom label and in a custom colour, for debug purposes.