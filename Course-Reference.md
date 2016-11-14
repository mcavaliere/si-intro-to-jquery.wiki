# Startup Institute - Intro to jQuery
## Course Outline

This is a rough list of things that are important getting started with jQuery. We may not get to cover all of this in class, but review them and research them individually ongoing. They're all important, and will take practice to understand fully. 

**More resources for the class can be found in [the course CodePen](http://codepen.io/mcavaliere/pen/mOERyM).*****

### What is jQuery?

jQuery is a JavaScript library that makes doing things in JavaScript easier. 

* Used on millions of websites. 
* Saves time, work, and thinking

### Plain Ol' JavaScript vs jQuery

```js

// Plain old JavaScript.

document.addEventListener("DOMContentLoaded", function() {
	var links = document.getElementsByTagName("a");
	
	for (var i=0; i<links.length; i++) {
		links[i].classList.add("link1");
	}	
});



// Same code in jQuery. 
 
$(function(){
	$("a").addClass("highlighted");
});
```



### Important Concepts

* The [ready() function](http://www.w3schools.com/jquery/event_ready.asp)
* Elements
	* Selecting Elements
		* [Selectors](http://api.jquery.com/category/selectors/)
		* Traversal
	* Manipulating Them
		* .addClass() / .removeClass()
		* .attr() / .prop()
	* Looping Through Them
	* 	.each()
	* Getting Information About Them
* Getters & Setters
* Events
	* Common Types of Events
		* click
		* mouseover / mouseout / hover
		* page load
		* focus / blur
	* Working With Events
		* [.on()](http://api.jquery.com/on/)
	* Callback Functions
* jQuery Documentation







	
	



