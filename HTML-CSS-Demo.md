HTML:<br>

Compare Card:<br>
https://github.com/DrFlamngo/special-waddle/blob/main/index.html#:~:text=%3C/div%3E-,%3Cdiv%20class%3D%22card1%22%20id%3D%22compcard%22%3E,%3C/div%3E,-%3Cbr%3E

Add Card:<br>
https://github.com/DrFlamngo/special-waddle/blob/main/index.html#:~:text=%3Cbr%3E-,%3Cdiv%20class%3D%22card1%22%20id%3D%22addcard%22%3E,%3C/div%3E,-%3C/body%3E

CSS:<br>
card1 class, used for both cards<br>
https://github.com/DrFlamngo/special-waddle/blob/main/styles.css#:~:text=/*%20card%20*/,%7D

Cool Background:<br>
Starts with this line of HTML:
https://github.com/DrFlamngo/special-waddle/blob/main/index.html#:~:text=%3Cdiv%20class%3D%22card%22%20id%3D%22bckcard%22%3E

Then in CSS this code creates the style of each background box. <br>
https://github.com/DrFlamngo/special-waddle/blob/main/styles.css#:~:text=/*%20background%20*/,%7D

JavaScript:<br>

This creates an array with all the img's from the img folder to be added to the background:<br>
https://github.com/DrFlamngo/special-waddle/blob/main/javascript.js#:~:text=//%20Add%20image%20here,jpg%22%2C%22Pirates.jpg%22%5D%3B


This 
1. first creates a loop to create a card for each image until it reaches 100 cards.
2.creates the position of the entire background from the left and then from the right. (posL/posT)<br>
3. takes that area and creates a random number for the location of the card.<br>
4. creates r for the rotation of each card.<br>
5. creates a random num and uses it to select an image from the array. (l)<br>

https://github.com/DrFlamngo/special-waddle/blob/main/javascript.js#:~:text=let%20posL%20%3D%20400,images/%22%2BimgArr%5Bnum%5D%3B

This is what puts it all together <br>
1. creates the background img using l<br>
2. uses r to rotate it randomly <br>
3. uses posL and posT to position it randomly<br>
https://github.com/DrFlamngo/special-waddle/blob/main/javascript.js#:~:text=console.log(r)%3B-,%24(%22body%22).append(,)%3B,-%7D



