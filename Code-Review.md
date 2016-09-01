Hey Irsyad, nice work with the bomb city assignment! 

Just some comments from me: 

### General comments on the javascript code
1) Good use of for loops to reduce code repetition (e.g. on lines 11-15):
```
for (var i = 0; i < image.length; i++) {
  var picture = image[i];
  picture.addEventListener('click', cut);
};
```
2) Good use of functions (and parameters in functions) to avoid repetitive code.

3) Your understanding of setInterval and clearInterval is also quite good.

4) I think you understand DOM manipulation quite well (e.g. adding event listeners, removing event listeners, etc). For your next assignment, you can challenge yourself to achieve the same functionality with jQuery, if you'd like to. 

Keep up the good work!


