**Welcome to our Front-end page!
<br>
Here you'll find everything you want to know about the codes we used for our frontend.**<br><br>
Maartje and Pleun are our frontend developers. <br>
The front developers are responsible for the looks of the game.<br>
It's their job to make the game look good. Is it attractive to play?<br>
They make sure every object we need is on screen.<br>
They create the cards with the numbers, the buttons and the words.<br>

*Main card*<br>
Their first task was creating our main bingo card.<br>
They decided that they could just import a picture from Google.<br>
After they had imported the picture and put it on screen they stuck a 3D-object to the picture, a plane.<br> You can find these objects underneath the header GameObject and select cube<br>
In the plane they stuck the picture to they made another plane so they could create numbers or text on the bingo card.<br>
You have to move the new object to the first one you made and make it 'a child' of the first plane.<br>
The next step was to get text on the plane, for that they had to delete the meshfilter that was already on the 'childplane', and put a new component on there. This component is a new mesh filter called mesh-text.
<br>When you add the component you can find the text-mesh underneath the mesh header.<br>
Now you can put anything you want in your text space and it will appear on the 3D-object and on the bingo card.<br> 
After that you have to add the script created by the back-end developers to generate the random numbers.<br> After that you make sure you copy this plane to all the other boxes of the bingo card, but make sure every column has a different script so the numbers that appear in column B are within it's range. 

*Second card*<br>
This second card shows all of the numbers available for the game.<br>
At first they created a second plane. They chose for the 3D-object cube and spread it out to become a flat rectangle. After that you can give it every colour or pattern you want. Maartje and Pleun chose to use the wooden pattern. You can drag the colour or pattern to the plane you made. This is how we call it your 'Bingobak'.<br>
After that you place the 3D-object 'Sphere' in your 'Bingobak'. Copy the 'Sphere' to create 5 columns with 14 rows underneath it. Now you have 70 balls laying on your 'Bingobak'. Every row ball in the row gets its own colour corresponding with the colour of the letter of the word bingo or whatever colour you want.<br>
Now we have to make sure every ball gets a number on it. When that number comes out of the number generator the ball with that number on it changes colour. This way the player can make sure they crossed off the correct numbers on their bingo card.


*Wheel*<br>
Our third task was to make our wheel, the wheel that generates the numbers for the bingo.<br>
We made the wheel at the end, because we wanted to be able to create the random numbers first.<br>
The back-end developers tried to generate those random numbers.<br>
Once we had those random numbers, we were able to make a wheel.<br>


