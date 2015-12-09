# Documentation

### This page is for documenting the options available to the carousel.

| Variable               | Type    | Default | Description                                                                                                                 |
|------------------------|---------|---------|-----------------------------------------------------------------------------------------------------------------------------|
| max-items              | int     | 5       | max number of items to be displayed at max width. (As part of the design specs, it will also display part of the next item) |
| max-item-width         | int     | 200     | (in pixels) the maximum width of each product being displayed                                                               |
| max-item-height        | int     | 200     | (in pixels) the maximum height of each product being displayed                                                              |
| mobile-screen-size     | int     | 320     | (in pixels) the size where you’d like a change in display from regular carousel view to mobile                              |
| max-mobile-items       | int     | 3       | the number of items to display below “mobile-screen-size”                                                                   |
| max-mobile-item-width  | int     | 100     | (in pixels) the maximum width of each product being displayed                                                               |
| max-mobile-item-height | int     | 100     | (in pixels) the maximum height of each product being displayed                                                              |
| display-arrows         | boolean | TRUE    | whether or not to display arrows at the end                                                                                 |
| arrow-class            | string  |         | a css attribute to give the arrow <div> to allow for control over the arrow look and feel                                   |
| display-scrollbar      | boolean | TRUE    | whether or not to display the scrollbar at the bottom of the carousel                                                       |
| animate-transition     | boolean | TRUE    | whether or not to animate the transition when the arrows are clicked                                                        |
| transition-speed       | int     | 500     | Number of milliseconds it takes to transition                                                                               |
| rtl                    | boolean | FALSE   | Change the slider direction to right-to-left (for foreign country usage)                                                    |
| additional-item-class  | string  |         | Add an additional class to each product <div> to give more control to the designer                                          |