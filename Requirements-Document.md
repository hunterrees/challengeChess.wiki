# Challenge Chess Requirements Document

[View PDF Version Here](https://drive.google.com/open?id=0B0WF2PS5NH4mWk0xdjdHR0ZUOHM)<br>

**Purpose of Document**

The purpose of this document is to give an overview of our product and the specific requirements associated with the overall product we hope to complete.

**Product Purpose**

Our goal is to create an elegant chess application that allows for users around the world to play against each other and an A.I. that learns as it plays. While there are many chess apps out there, we believe our app’s cloud-based machine learning A.I. component makes it unique.


**Minimal Viable Product**

The key below outlines the importance of each individual requirement. All Critical requirements are part of our minimal viable product. On a high level our MVP will include the following:

* Ability to Register & Login to our app using an account
* Local Gameplay against an A.I.
* Online Gameplay against another user
* Online Gameplay against our machine learning A.I.

**_Key_**<br>
Critical – C<br>
Important – I<br>
Extra - E<br>	

## User

-	1. **Registration**<br>
a.	User creates an account with username, email, and password **C**<br>
b.	Information from created account will be stored on server **C**<br>
c.	User is logged in once registration is completed **C**<br>
d.	Users can register using Facebook or Google account **I**<br>
e.	Registration involves email verification **E**<br>
-	2. **Login**<br>
a.	Users can login in using either email or username **C**<br>
b.	Users are brought to the navigation page once login is successful **C**<br>
c.	Server returns user cookie after successful login (used to later validation) **C**<br>
d.	Users do not have to login for local play **I**<br>
-	3. **Account Information**<br>
a.	User’s profile information is stored server-side, can be viewed on the app, and include win/lose ratio, ranking, and friends **I**<br>
b.	User’s account information (password, email, etc.) can be update after initial registration **I**<br>
-	4. **User Interaction**<br>
a.	Users have friends lists **I**<br>
b.	Users can chat with their opponent during games **I**<br>
c.	Users can view each friends’ profiles **I**<br>
d.	If user is logged into Facebook, then their Facebook friends who play Challenge Chess as well are added to their friend list **E**<br>
e.	Users are ranked based on win/lose record. This information is part of each user’s profile **E**<br>
-	5. **Additional Features**<br>
a.	Users can change basic settings **C**<br>
--     i.	Background of App<br>
--    ii.	Board & Piece Color<br>
--   iii.	Sound Effects<br>
b.	Users can purchase skins for pieces and boards in store **E**<br>

## Local Gameplay
-	6. **Moves**<br>
a.	On a player’s turn, when a piece is selected its valid moves are highlighted **C**<br>
b.	Movement of player’s pieces will only be allowed on their turn **C**<br>
c.	On a player’s turn they can offer a draw **C**<br>
d.	On a player’s turn they can resign **C**<br>
e.	A player can undo their previous move **E**<br>
-      7. **Overall**<br>
a.	Board orientation can be rotated **I**<br>
b.	Timer at the bottom screen keeps track of allotted time remaining **I**<br>
c.	When timer runs out for a player, the opponent wins **I**<br>
d.	Music plays while game is occurring **E**<br>
-      8. **Single Player vs AI**<br>
a.	Difficulty of AI can be changed between games **C**<br>
b.	AIs will be local and will not make any calls to the server **C**<br>

## Online Gameplay

-	9. **Creating Match**<br>
a.	Users can create match with a user by inputting their username/email **C**<br>
b.	While waiting for response from server loading screen will appear **C**<br>
c.	Server returns a game cookie once a game begins (used for later validation) **C**<br>
d.	User can create match by selecting someone on friend’s list **I**<br>
e.	Users can begin a match with any random user **E**<br>
f.	Users will be paired with similarly ranked users in a random match **E**<br>
-	10. **Overall**<br>
a.	When the game ends a win/lose display appears (corresponding with the result of the game for the player) **C**<br>
b.	Timer mechanism similar to Local Gameplay (7.b – 7.c) **I**<br>
c.	Timer information is stored on the server and relayed to both users **I**<br>
d.	Users can play multiple games at the same time **E**<br>
e.	Users can restore a game if the last move was within 24 hours **E**<br>
f.	Users can use a customized AI as their player **E**<br>
-	11. **Move Verification**<br>
a.	All Critical requirements of Moves Local Gameplay (6.a – 6.d) **C**<br>
b.	Moves are sent to the other client through the server **C**<br>
c.	Moves are verified as valid by the other client (all game logic is client-side) **C**<br>
d.	Moves are verified as part of the correct game by the server (using user and game cookies) **C**<br>

## Machine Learning

-	12. **Gameplay**<br>
a.	AI has correctly learned the rules of chess and therefore does not ever attempt illegal moves **C**<br>
b.	AI can make smart moves based on a minimax algorithm that looks at least two moves ahead **C**<br>
c.	AI can play against many users at a single time **C**<br>
d.	AI can make smart moves based on analyzing at least five moves ahead **I**<br>
e.	AI can adjust its playing level depending on the ability of the user **E**<br>
f.	Users and adjust the AI to play a certain way or favor certain moves **E**<br>

## User Interface

-	13. **Views in App**<br>
a.	Login/Register View **C**<br>
b.	Navigation View **C**<br>
--    i.	Player vs Player Online<br>
--   ii.	Local Play (2-Player and Local AI)<br>
--  iii.	Player vs Machine Learning AI<br>
--   iv.	Profile<br>
--    v.	Settings<br>
c.	Profile View **C**<br>
d.	Settings View **C**<br>

## Technical Requirements 

-	14. **Client Application**<br>
a.	Android programmed in Java using Android Studio **C**<br>
b.	iOS programmed in Swift using XCode **C**<br>
c.	GUI aspects are native, but game logic and AI use interfaces **C**<br>
-	15. **Game Logic**<br>
a.	C++ **C**<br>
b.	Interface to verify current board state as valid **C**<br>
c.	Interface to verify the validity of specific move **C**<br>
d.	Interface to return possible moves for a given piece **C**<br>
-	16. **Local AI**<br>
a.	C++ **C**<br>
b.	Difficulty can be changed at creation (scale of 1-10) **C**<br>
c.	Does not make use of any server calls **C**<br>
d.	Uses the Game Logic interfaces like a normal user would **C**<br>
-	17. **Database**<br>
a.	SQL or Postgres **C**<br>
b.	Users, Games, and Moves are each stored in a relational database table **C**<br>
c.	Passwords are hashed and salted **C**<br>
d.	Machine Learning AI learns proper and advantageous chess moves through a large database of previously played games **C**<br>
e.	AI database is continually updated the more games that are played by users **C**<br>
-	18. **Machine Learning AI**<br>
a.	Use alpha-beta pruning to make the algorithm faster **I**<br>
b.	AI analyzes board states through neural networks **I**<br>
c.	AI correctly weights game outcomes so that inexperienced users do not actually make the AI worse **I**<br>
-	19. **Server**<br>
a.	Java using Spring Boot **C**<br>
b.	No game logic is used on the server **C**<br>
c.	End-to-end encryption (HTTPS) **C**<br>
d.	REST API using JSON objects in the request & response body **C**<br>