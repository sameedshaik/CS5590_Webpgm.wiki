# Part1 Question: Develop a Tic-Tac-Toe game with Angular JS 
 1)Define an empty board (33) [It can be any mm, but minimum 3*3]
 2)Create 2 players [It can be any no of players but minimum 2]
 3)Create recursive method to fill the blocks until any of the players wins the game


Tic Tac Toe: there will be 2 players here, having X and Y as their represents respectively, they should make their represent(X or O) in 3 continuous boxes horizontally, vertically or diagonally.


Home page for tic tac toe.Click on the game,Players will switch turn between users and marks the cell on the game. Click on the "New Game" will clear the game and restart the game. 
![output of the game](https://github.com/sameedshaik/CS5590_Webpgm/blob/master/lab%20project%202/tic%20tac/documentation/game%20output.png?raw=true)



here we write  4 different FOR loops for horizontal match, vertical match, diagonal match and anti diagonal match. So that it can detect who wins, which is a part of a game.
if the game ends up in winning (X or O). Then the output will resemble like this.
![after winning](https://github.com/sameedshaik/CS5590_Webpgm/blob/master/lab%20project%202/tic%20tac/documentation/after%20win.png)



if no one reaches the one of the 4 matches (horizontal, vertical, diagonal and anti-diagonal) then the result will be a tie 
if its a tie game. the output is displayed like this
![tie game](https://github.com/sameedshaik/CS5590_Webpgm/blob/master/lab%20project%202/tic%20tac/documentation/tie%20game.png)




the main logic of the game is given below
![main logic](https://github.com/sameedshaik/CS5590_Webpgm/blob/master/lab%20project%202/tic%20tac/documentation/main%20logic.png)

## 2. Video Search(using YouTube API)1.
At first created a youtube api key using my google account. this API key is used in the code to get the search result from youtube. 
![api key ](https://github.com/sameedshaik/CS5590_Webpgm/blob/master/lab%20project%202/youtube/documentation/1%20a%20youtube%20api%20key.png)




I used http services in AngularJS to perform YouTube API call then use loop the result around with data-np-repeat. Each iteration of the loop will insert a iframe tag: 
output view of the resultant youtube API
![youtube output](https://github.com/sameedshaik/CS5590_Webpgm/blob/master/lab%20project%202/youtube/documentation/1%20youtube%20output.png)





output of the search list

![output search](https://github.com/sameedshaik/CS5590_Webpgm/blob/master/lab%20project%202/youtube/documentation/1%20youtube%20output.png)



full video list of resultant search
![all resultant videos](https://github.com/sameedshaik/CS5590_Webpgm/blob/master/lab%20project%202/youtube/documentation/3%20all%20the%20videos.png)





this is the main part of code with API mentioned in it
![](https://github.com/sameedshaik/CS5590_Webpgm/blob/master/lab%20project%202/youtube/documentation/4%20youtube%20logic%20code.png)