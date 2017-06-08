****JavaScript Addon for your project (****_require jQuery!_****)****
***
This pakage contains object with 3 methods: 
1. attributes
1. content
1. tag
***
**attributes (**_Object $object_**)**;
---
![attributes](https://image.prntscr.com/image/MEKoHXuASn6D9QCp7t02nA.png "Code func attributes()")
function returned attribites kit. It can be inserted into any of the tags so as not to register inline. 
To output the attributes you just need to describe the code:
````````
$(selector).append("<span"+tags.attributes({attributes: {id: 'id', class: 'class'}})+"></span>");
**Output:** <span id="id" class="class"></span>
````````


