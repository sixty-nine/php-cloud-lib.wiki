## About the Usher

The `Usher` is responsible to find the position of the words in the cloud.

When it tries to place a word it will:

 * Calculate the metrics of the word
 * Ask a Placer for a position to try
 * Ask the Mask to check if this position free 
 * If it is then the place is found, add the word to the mask
 * Otherwise ask for a new place to try, and continue

## About the Mask

The mask is responsible for keeping the position of the inserted words and checking if a position free or not.

### The simple mask

This mask will simply store the bounding boxes of the words.
To check if a position is free, all the stored boxes are checked for collision.

PRO: It is relatively fast because the number of boxes to stores remains relatively low.

CON: The bounding box of a word is not very precise with words having letter hitting the cap line or the descent line.

### The precise mask

The precise mask does not store the bounding box of the whole word but a bounding box per letter of the word.

PRO: It is much more precise with words having letter hitting the cap line or the descent line.

CON: It stores many more boxes than the simple mask, thus it takes more time to check for collisions.
