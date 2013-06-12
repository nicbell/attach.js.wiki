```html
<div data-attach="Plugin1 Plugin2">
..
</div>
```
```js
Attach.add('Plugin1',function(el){
..
});
Attach.add('Plugin2',function(el){
..
});
```
```js
$(document).ready(function(){
  Attach.run();
});
```