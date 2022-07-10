* View Groups and View Hierarchy
   * all visual elements are children of the View class
   * all views have a width, height, and background
   * location:
      * left and top coordinates
      * width and height
      * expressed as density independent pixel (dp)
         * based on physical density of screen
   * **View group** - primary job is to contain other views
   * **LinearLayout** - view group where you can arrange views horizontally and vertically
   * Views are inflated to create a hierarchy of view objects
      * android system creates and draws this view hierarchy, it is traversed
      * view hierarchy can get complex the deeper it is
   * **constraint layout** - layout that promotes flat view hierarchy and optimized for laying out its views
      * best for arranging a small number of views or view groups
