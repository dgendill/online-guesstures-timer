# Online Guesstures Timer

The party game guesstures is usually played with a timer device where you insert the 3 cards the player is suppose to act out. Every 15 seconds, one of the cards on the left will fall and the player will lose those points.

If don't have this device and only have the guessture cards, that's ok, you can still play by using this timer and some slightly modified play setup.

First, have the acting player select the 3 card they'll act out. Instead of placing the cards in the device, have them lean the cards vertically against some object like a stack of books. You just want the cards to visible to the player at all times.

Then, open the Online Guesstures Timer and press start when the player is ready.

If someone guesses the 1st card, then the player should press the first "GOT IT" button instead of grabbing the card.

If someone guesses the 2st card, then the player should press the second "GOT IT" button.

If someone guesses the 3rd card, then the player should press the third "GOT IT" button.

Each of these buttons will be disabled after 15 seconds like it would with the original timing device. If you don't press the button in time, then the button will change to "MISSED" and you'll have to move on to the next card.

Once the player has acted out all cards or the timer is up, then the round ends.

# Future Improvements

Although this timer works, there are a few improvements that would make it better.

1. The [Screen_Wake_Lock_API](https://developer.mozilla.org/en-US/docs/Web/API/Screen_Wake_Lock_API) should be used to prevent the screen from going to sleep while the game is up.

2. The audio that is played while the game is running might be a little annoying right now and should be reworked to be less intrusive but still loud enough to indicate a round is in progress.

3. When a card is missed a noise is played to indicate the card is no longer in play. This noise is pretty subtle and not very noticeable right now.