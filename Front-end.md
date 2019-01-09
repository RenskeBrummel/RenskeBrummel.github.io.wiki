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
After they had imported the picture and put it on screen they stuck a 3D-object to the picture, a plane.<br> In the 3D-object they stuck the picture to they made another plane so they could create numbers or text on the bingo card.<br>
You have to move the new object to the first one you made and make it 'a child' of the first plane.<br>
The next step was to get text on the plane, for that they had to the meshfilter that was already there on the 'childplane', and put a new component on there. This component is a new mesh filter called mesh-text.
<br>When you add the component you can find the text-mesh underneath the mesh header.<br>
Now you can put anything you want in your text space and it will appear on the 3D-object and on the bingo card.<br> 
After that you have to add the script created by the back-end developers to generate the random numbers.<br>
Than the frontend had to be linked to the backend.<br>
And finally, you also have to make sure there is a button, where the player can click, when he or she has bingo.<br>

*Second card next to the bingo card*<br>
This second card shows all of the numbers which can be randomly generated.<br>
Maartje and Pleun started out with a second card (a second plane).
The first goal was to get the correct amount of balls on the plane underneath the correct letter of the word BINGO.<br>
The second goal was getting the corresponding numbers on the balls.<br.
And their third goal was to give the balls with the numbers a colour (the colour corresponding with the colour of the letter) when the number came out of the random number generator.<br>


*Wheel*<br>
Our third task was to make our wheel, the wheel that generates the numbers for the bingo.<br>
We made the wheel at the end, because we wanted to be able to create the random numbers first.<br>
The back-end developers tried to generate those random numbers.<br>
Once we had those random numbers, we were able to make a wheel.<br>


