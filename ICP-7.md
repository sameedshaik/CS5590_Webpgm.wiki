# Introduction to D3  (JSON,CSV,SVG)

## Creating a tree which is zoomable, collapsable and can be drag and dropable

![immediate output](https://github.com/sameedshaik/CS5590_Webpgm/blob/master/ICP%207/documents/1%20actual%20output.png)

1)(zooming  is already explained in the class)

![zoomed output](https://github.com/sameedshaik/CS5590_Webpgm/blob/master/ICP%207/documents/2%20Zoomed.png)


2)collapse: this is the main logic for collapse
 
 function collapse(d) {
        if (d.children) {
            d._children = d.children;
            d._children.forEach(collapse);
            d.children = null;
        }
    }

    function expand(d) {
        if (d._children) {
            d.children = d._children;
            d.children.forEach(expand);
            d._children = null;
        }
    }


here, if the parent node is having child node, then this function will get activated and the nodes will be collapsed to the parent node.


this is the collapsed output 
![collapsed](https://github.com/sameedshaik/CS5590_Webpgm/blob/master/ICP%207/documents/3%20collapsed.png)



3) Drag n Drop
![drag n drop logic](https://github.com/sameedshaik/CS5590_Webpgm/blob/master/ICP%207/documents/drag%20n%20drop%20logic.PNG)
*To create a drag and drop first we have initialized a function initiate Drag in which we create two variables d and dom 
 node.
*If dragging node = d , then the ghost circle gets activated.
*If it gets not equal to d then then ghost circle will be terminated.
![dragging](https://github.com/sameedshaik/CS5590_Webpgm/blob/master/ICP%207/documents/5%20dragging.png)
![dropping](https://github.com/sameedshaik/CS5590_Webpgm/blob/master/ICP%207/documents/6%20dropping.png)