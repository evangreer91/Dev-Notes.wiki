* A view always defaults to 0,0 if no constraint is specified

* Absolute positioning is specified with layout_margin

* Relative positioning is specified in relation to other views

* adaptable constraints adapt to the size and position of the parent view
   * adding bias gives you more weight to one constraint over the other

* **ratio** - we can define one rigid constraint to be a ratio of the other constraint
   * constraint either width or height
   * set the other constraint to 0dp to indicate it is calculated
   * set attribute layout constraint dimension ratio

* chaining
   * linked together in a bidirectional connection
   * controlled by attributes set at the head of a chain
   * specify how the elements are spaced
