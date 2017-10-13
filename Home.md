Welcome to the CSharpMemoryGame wiki!

<start game>
#The flow of the hosting game:  
1. Generates the card layout.   
2. Goes in receiving mode   
3. Waits for a player to connect.  
4. Another player connects.  
5. Goes in sending mode.  
6. Sends over the list of cards.  
7. Goes in receiving mode.  
8. Waits for a confirm that cards are received.  
9. Waits to receive the other player's card selections and displays them.  
10. Goes in sending mode.  
11. Sends the cards that are turned.  
12. Goes in receiving mode.  
<repeat step 9 - 12 until all cards are guessed>  

The flow of the receiving game:  
1. joins a game.  
2. goes in receiving mode   
3. Waits for a list of cards.  
4. goes in sending mode.  
5. Sends over confirm that cards are received.  
6. Sends the cards that are turned.  
7. Goes in receiving mode.  
8. Waits to receive the other player's card selections and displays them.  
10. Goes in sending mode.  
11. Sends the cards that are turned.  
<repeat step 7 - 11 until all cards are guessed>  

Both players game keep a list of the cards that are guessed and update the score from just the information of the cards that are turned by the other player. Both sides calculate if the turned cards are a match and updates scores and list accordingly to that.