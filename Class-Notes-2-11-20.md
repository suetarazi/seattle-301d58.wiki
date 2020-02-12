#jQuery

Put jQuery tag just above <script> app.js </script>
resource of clickable jQuery things: [oscarotero.com](oscarotero.com) 

### former DOM manipulation vs the new jQuery way:
document.getElementByID('table'); becomes $('#table')

ex: 
$('div') - selects all the divs on a page
to select the first div only, can say either: $('div:first-child') or $('div')[0]

$('.small') - returns an array of elements with a class of small
$('#big') - returns element with the id of big
$('div p') - returns an array of all p elements that are under div tags

$('a[href="http://google.com"]') - selects anchor tags with href that link to google
$("select[name='username']")


### data-  (data dash) 
ex. 
<li data-favoriteFood="cherries">Cherries</li>
works like an id #

### jQuery Events;
selector.on

### jQuery .ready:
$().ready(callback);

### in jQuery, what is THIS?  
it is the thing you are clicking on!!! 

### Event Delegation:
ex. $('ul li').on('click', callback) - this will NOT work if the li's were created dynamically.  Ex: table created via DOM manipulation.  Will only work if li's hard coded in the HTML.  
Therefore, need to use different syntax to make it work:
$('parent').on('event', 'child', callback);
ex: 
$('ul').on('click', 'li', callback);   

***If you need access information, must put it in a callback function!!!

### Ajax Calls with jQuery
- goes out and collects info from a website and returns it to you
Ex:
$.ajax('http://google.com')
Ex:
$.ajax('filepath/images', {method: "GET", dataType: "JSON"}).then(data => //wait for data to come back, then do something cool with it!



