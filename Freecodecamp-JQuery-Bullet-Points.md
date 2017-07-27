* Code that you put inside the `document ready` function will run as soon as your browser has loaded your page:  
```
$(document).ready(function() {
    ......
  });
```
* Without the `document ready` function your code may run before your HTML is rendered, which would cause bugs  
* Put your inside the script tags:  
```
<script>
  $(document).ready(function() {
});
</script>
```
* `.addClass()` function adds classes to elements  
* To make all buttons bounce, select them with `$("button")` and add give them some CSS classes with `.addClass("animated bounce");:   
```
<script>
  $(document).ready(function() {
    $("button").addClass("animated bounce");
  });
</script>
```
* 



