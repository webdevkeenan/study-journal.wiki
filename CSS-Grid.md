# Objective 

Writing down what I learned about CSS Grid to reinforce it. I also plan to record how I utilize it in my product landing page.

# CSS GRID BASICS

## Enabling Grid

Like flexbox; you use the display property and add a value of "grid" to turn the elements inside of a container to turn the items within it into "grid" items. It appears that the grid items stretch to fill the entire space of the grid container unless otherwise specified. The "Justify-content" and "align-items" properties that are used in flexbox still appear to work with CSS Grid.

```
HTML 
__________
<body>
    <div class="container">
        <div class="box" style="background-color: blue;"></div>
        <div class="box" style="background-color: green;"></div>
        <div class="box" style="background-color: red;"></div>
    </div>
</body>

___________

CSS

___________

.Container {
   display: grid;
}
```

![Screenshot from 2023-08-12 17-45-21](https://github.com/webdevkeenan/product_landing-page/assets/42125735/99bbcccf-0008-4a4b-9d3f-2c5dded9d19b)


## Visualize CSS Grid with DevTools

CSS Grid can be viewed with the browser's development tools. (Right Click + Inspect) Within the "layout" section of the dev tools make sure that the grid container as well as the line, area numnber, and area names are checked.
It's possible to set custom names for the lines but I have not found a use for this yet. This may be useful for more complex layouts but for now it seems to make my projects take longer to complete. 

![Screenshot from 2023-08-12 15-15-25](https://github.com/webdevkeenan/product_landing-page/assets/42125735/31854b3e-862c-4613-b26e-a48e502a610e)

## Define CSS Grid Columns with grid-template (Columns and Rows)

Using CSS Grid has been somewhat difficult to grasp at first. But I am having fun with it. It appears to be more precise than Flexbox.
You can specify the exact amount of space you want your objects to take and the exact placement within the grid. With Flexbox you are limited to one dimension of movement across the X and Y axis. The items size can be set precisely with pixels. But it is best to use the "fr" (fraction) value. In most cases it is best to use relative units.

```
.container {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 1fr: 
  grid-template-rows: 1fr 1fr 1fr 1fr
}
```

Using Grid template allows the user to create a "grid" (if you will). This grid will still be there even if the user does not have any grid items within the grid container. I provided an example below:

![Screenshot from 2023-08-12 19-06-32](https://github.com/webdevkeenan/product_landing-page/assets/42125735/20f5c647-d3b6-4e11-81f6-b217dea66ba1)



## Combining Rows and Columns to Create Layouts

Elements can be moved around the page by creating a rule for each element within a grid and then specifying the location you want to move them with grid-column-start (or end) and grid-row-start (or end). You can use this property and value to control the size of the element. This is much easier to use than flex-grow/flex-shrink. So far it looks like there are situations when either flexbox or css grid would be more useful than the other. In the example below I demonstrate moving two divs around in a grid. 

```
HTML
_________
 <div class="container">
        <div class="box" id="box1" style="background-color: #FF5722">FIRST</div>
        <div class="box" id="box2" style="background-color: #FF9800">SECOND</div>

</div>


CSS
_________

.container {
    margin: 0 auto;
    width: 1000px;
    height: 1000px;
    border: 4px solid black;
    /** Grid **/

    /* Display: inline-grid; */
    Display: grid;
    grid-template: repeat(3, 1fr) / repeat(3, 1fr);
}

#box1 {
   grid-column-start: 2;
   grid-row-start: 3;; 
}

#box2 {
    grid-column-start: 2;
    grid-column-end: 4;
}

.box {font-size: 1.5rem;}

body {text-align: center;}




```
![Screenshot from 2023-08-13 19-38-24](https://github.com/webdevkeenan/product_landing-page/assets/42125735/1e982fe8-b880-4cea-8166-1e562d7a35f3)

## Span Keyword.

I'm really starting to grasp how I can use CSS Grid for layouts. Two interesting properties are grid-area and the span keyword. 
Grid area is just short hand to combine grid-row and grid-column. You can think of it this way:

```
.header {
 grid-area: grid-row-start / grid-column-start / grid-row-end / grid-column-end;
}
```

I rather just use grid row and grid column. It's great to understand this short hand but I feel like it may cause me to make mistakes or write code much more slowly.

As far the span keyword goes: You can use it to fill the space after your starting point. This is an excellent tool and I can see myself using it often in the future. 

```
.header {
  background-color: #f44336bb;
  grid-column: 1 / span 5;
  grid-row: 1 / 2;
  grid-area: 1 / 1 / 2 / span 5;
}

```

## The Grid Area Property is AWESOME.

This is the happiest I have ever been with a layout property since understanding margin: 0 auto will center block elements with a specified width. You can specify the position by assigning names within a grid. The name must be exactly the same as what you entered in the grid. Soace can be created by using a period in the place of a name.

```
#container {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  grid-template-rows: repeat(4, 1fr);
  grid-template-areas: 
    "header header header header header"
    "nav article article article ads"
    "nav article article article ads"
    "nav footer footer footer footer"

}

.header {
  background-color: #f44336bb;
  grid-area: header;
}
.nav {
  background-color: #e91e63bb;
grid-area: nav;
}
.article {
  background-color: #9c27b0bb;
grid-area: article;
}

.ads {
  background-color: #673ab7bb;
  grid-area: ads;
}

.footer {
  background-color: #2196f3bb;
  grid-area: footer;
}

```
![Screenshot from 2023-08-14 13-38-20](https://github.com/webdevkeenan/product_landing-page/assets/42125735/688bea47-d2a4-4f30-ab30-ba8509f185ed)


Empty spaces can be created by using a period in place of a name. As far as I can tell by playing around with it; you have to leave one cell or the entire grid will break. Also certain cells (such as the inner cell) do not play as well. I will do more research on why this is the case.


```
#container {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  grid-template-rows: repeat(4, 1fr);
  grid-template-areas: 
    ". . .header ."
    ". article article article ."
    "nav article article article ads"
    ". . . . footer"
}
```
![Screenshot from 2023-08-14 18-16-30](https://github.com/webdevkeenan/product_landing-page/assets/42125735/8c7b4c9f-4f36-4186-8d13-74119df72754)

## The Implicit Grid.

When you define tracks with the grid-template property the elements within the track refer to the explicit grid. The free space outside of the *explicit* grid refers to the *implicit* grid. If the element is too big it will overflow outside of the grid container but you can control it automatically with the grid auto row property.


+ Grid-auto-flow: row (and column)
  + Changes the direction of the grid items. Grid row is the default.

+ Grid-auto-flow: column row dense;
  + Fill gaps in a specified direction.

+ Grid-auto columns and the implicit grid.
  + Addresses elements that are added outside the bounds of the explicitly defined grid.

# Creating Responsive Grids

### Minmax Function

You can make grids responsive by using the minmax function. The minmax function takes two values. The first value is the minimum and the second value is the maximum. This can be used to specify that the grid-items can get no larger than a fixed unit and no smaller than a fixed unit. The example below shows this in action. 

* Note this function can be combined with the repeat function. 

```
.container {
    width: 70%;
    height: 1000px;
    margin: 0 auto;
    border: 2px solid black;
    display: grid;
    grid-template-columns: repeat(2, minmax(100px, 400px));
    grid-template-rows: repeat(4, 1fr);
}
```
Grid items are unable to grow larger than 400px.
![Screenshot from 2023-08-21 18-52-45](https://github.com/webdevkeenan/study-journal/assets/42125735/556090f1-c647-4438-a8df-bfb7c7c5dcfc)

Grid items are unable to shrink smaller than 100px. The items begin to overflow at smaller screen sizes.

![Screenshot from 2023-08-21 18-53-13](https://github.com/webdevkeenan/study-journal/assets/42125735/24f62c25-3e41-41d5-b8c8-10d611b7edae)

### Automatic Responsiveness with Auto Fit

Combining the CSS Grid with Media queries is a great way to make responsive layouts. But perhaps an even more powerful tool (and my favorite) is the Auto Fit property. We use this this keyboard in the repeat function. Example:

```
.container {
    width: 70%;
    height: 500px;
    margin: 0 auto;
    border: 2px solid black;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
   /*  grid-template-rows: repeat(4, 1fr); */
}

```
* Note this gif displays auto-fill in action. I will explain the difference below.
![7whpfl](https://github.com/webdevkeenan/study-journal/assets/42125735/b4ec55aa-1f4a-4066-9e0c-2dcc5f371e47)


This is an extremely powerful tool and will make layouts much easier for me in the future. The important thing to understand is the difference between the *auto-fit* and *auto-fill* keywords. Both keywords behave similarly but the key difference is that:

Auto-fit: will fit as many columns as it can into the allocated space.
![Screenshot from 2023-08-21 19-26-29](https://github.com/webdevkeenan/study-journal/assets/42125735/2e973747-9204-4746-b945-8c0faa9b0133)

and

Auto-fill: will fill as much space as it can, even if there is no content. It won't expand or grow them to fit the space.

![Screenshot from 2023-08-21 19-25-58](https://github.com/webdevkeenan/study-journal/assets/42125735/360e6347-ad20-440d-aa04-2d244f5239bf)


That's pretty much it! Time to practice by building cool projects. 