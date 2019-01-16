# Glenn's dev notes:

If we use the text functions from the matrix library, we are constrained to do a full character.  If I'm doing scrolling text, I want the edges to be able to span characters, so i'm gonna have to do it pixel-column by column.


I'll define the "buffer" as the full array of stuff I wnat to send...probably 8 pixels high by...hmmm...maybe 80 characters?
  I'll have a function that takes a string and converts it to the right pixels...I think 5 at a time, with one column of "space".  


Once the buffer is populated, I need to keep track of where the "left end" of the string is...and I want to scroll right to left (bacwards from reading), so that the user sees the left characters first.  I'll have to draw 8 pixels at a time (each column).


To get the scrolling right, I'm gonna start with just doing a small one dimensional array in a small window.  

Then make it 2 pixels high (to get the array math right)
