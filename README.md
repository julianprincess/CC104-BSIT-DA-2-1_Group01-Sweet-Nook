BSIT-DA-2-1_Group01-Sweet-Nook 
PANGASINAN STATE UNIVERSITY
BAYAMBANG CAMPUS
Bachelor of Science in Information Technology 

-------SWEET NOOK-------
Customer Queue Challenge



Final Project Documentation
CC104 – Data Structures and Algorithm


Submitt by:
ABULENCIA, KHLOIE F.
JUIAN, PRICESS MAE C.
SAYGO, MA. JIAN SHANTEL SAYGO G.  
TERRADO, BLESSED AMOR

I.	Project Overview
Sweet Nook is a bakery game that you can play in a web browser. You play as a baker who serves customers the cakes they ask for. Customers arrive with different orders, and the player must serve them correctly while keeping track of their waiting time.
The game has a customer line, different cakes, baker customization, points, lives, combos, levels, gem rewards, and an accessory shop. As the game progresses, customers and orders create challenges that require the player to make quick and correct decisions.
Sweet Nook was made using HTML, CSS, and JavaScript. HTML builds the game page, CSS controls how it looks, and JavaScript makes the game work.

Purpose of the Project
This project shows how data structures and algorithms can be used in a game. The game uses arrays and objects to organize information. It also uses a queue to serve customers in the order they arrive.
The project features are the following:
•	Customer queue and cake-order management
•	Baker character selection and customization
•	Five cake types and different customer types
•	Score, lives, combo, timer, and level progression
•	Gem rewards and an accessory shop
The project mainly focuses on working game logic and the practical use of data structures and algorithms, supported by a simple, cute, comforting and colorful bakery theme.

___________________________________________________________________________________________________________________________________

II.	Group Members
ABULENCIA, KHLOIE F. – Game Logic Improvements
JUIAN, PRICESS MAE C. – Game Development and Queue Implementation
SAYGO, MA. JIAN SHANTEL SAYGO G. – Code Correction and Game Function Updates
TERRADO, BLESSED AMOR – HTML and Canvas Improvements

The Sweet Nook project was completed through the cooperation of the group members. Each member contributed to planning, designing, programming, testing, documenting, or presenting the game. The table below identifies the members and their responsibilities.

Summary of Group Work
The group worked together to develop the game concept, organize the project files, create the game interface, and implement the gameplay features. Members also helped check the game for errors and prepare the required documentation.
Each member should be able to explain the part of the project they worked on and understand the main features of the finished game. Contributions written in this section must be accurate and should reflect the work actually completed by each member.

Project Information
Item	                                        Details
Project Title	                                Sweet Nook – Bakery Game
Course	                                        CC104 – Data Structures and Algorithms
Programming Technologies	                    HTML, CSS, JavaScript
GitHub Repository Name	                        CC104-BSIT-DA-2-1_Group01-Sweet-Nook
Section	                                        BSIT DA 2 - 1

Before submitting, replace all bracketed placeholders with the correct names, contributions, section, and repository link.

___________________________________________________________________________________________________________________________________


III.	Game Objective (Mechanics)
The main objective of Sweet Nook is to operate a bakery by serving customers correctly and efficiently. Each customer arrives with a specific cake order. The player must identify the requested cakes, serve them in the correct order, and make sure customers do not wait longer than their allowed patience.

What the Player Must Do
•	Serve the customers according to their arrival order.
•	Check the cake icons in each customer's order.
•	Select and serve the cakes that match the customer's request.
•	Complete orders before the customer's patience runs out.
•	Earn points by serving orders correctly and maintain combos.
•	Manage the available lives and progress through the levels.
•	Collect gem rewards and use them to purchase or equip accessories.

Winning and Losing
The player aims to complete the bakery shift and progress through the game's five levels. The game tracks the player's score, served customers, remaining lives, and time. The player loses when all available lives are used. The final game result is shown on the Game Over screen.
The game also includes a customer-serving target and level rewards. Check the final version of the game to confirm the exact success condition and reward behavior before presenting this section to the instructor.

Skills Practiced
Sweet Nook encourages quick decision-making, attention to detail, time management, and following a correct sequence of tasks. The player must remember that the first customer in the waiting line should be served before the customers behind them.
The objective connects the bakery theme to the DSA lesson: customers are managed in an organized line, while arrays and objects keep the customer and order information available to the program.
 
___________________________________________________________________________________________________________________________________


IV.	Gameplay Instructions

Follow the instructions below to play Sweet Nook. The game is controlled through the buttons and clickable elements shown on the screen.

Starting the Game
•	Open the game in a web browser.
•	Select Play on the title screen.
•	Choose the baker's appearance on the character selection screen. You may change the available appearance options or choose a preset.
•	Start the game. First-time players may use the tutorial to learn the basic actions.
Serving Customers
•	Watch the waiting line and identify the customer at the front.
•	Call the next customer to the counter. The game processes customers in arrival order.
•	Check the customer's order bubble to see which cakes are requested.
•	Click the cake buttons that match the order. If the customer requests more than one cake, complete each requested item.
•	Continue serving the next customer after the current order is completed.

Managing the Game
•	Watch the patience timer and serve customers before they leave.
•	Avoid selecting the wrong cake because incorrect actions can affect the game and may cost a life.
•	Keep track of the score, lives, combo, level, and remaining time displayed on the screen.
•	Complete level objectives to progress and receive available rewards.

Using the Accessory Shop
Open the shop to view available accessories. Use earned gems rewards to purchase items, then select an owned item to equip it to the baker. Follow the on-screen buttons to return to the game or the previous screen.

Helpful Tip
Always check the first customer's order carefully before selecting a cake. Serving customers in the correct sequence and choosing the correct cakes will help you manage the bakery more successfully.

___________________________________________________________________________________________________________________________________

V.	Data Structures Used

Data structures are ways of organizing and storing information so that a program can use it efficiently. Sweet Nook uses JavaScript arrays and objects to store the information needed during gameplay.
A. Arrays
An array stores multiple values in one variable. Sweet Nook uses arrays for groups of related information.
		
Arrays/Property	Purpose in the Game
game.line	Stores the customers waiting in the line. The first customer is at index 0.
customer.orders	Stores the cake indexes requested by a customer.
customer.done	Stores true or false values to show whether each requested cake has been served.
game.levelCustomers	Stores the planned customers for the current level.
game.leaving	Stores customers who are walking away during an animation.
game.particles	Stores visual particles such as hearts and stars used in effects.

B. Objects
An object stores related information using properties. In Sweet Nook, each customer is represented by an object. It contains information such as the customer's ID, type, appearance, orders, waiting time, position, and current state.

The game also uses a main game object to keep track of changing information, including the customer line, current customer at the counter, score, lives, combo, level, timer, and other gameplay values.

Why These Structures Are Useful

Arrays make it easier to add, remove, and check groups of customers or orders. Objects keep information about one customer or the overall game together. These structures help the program organize the game data and update the screen as the player performs actions.

The customer line is especially important because it uses an array to represent a queue. The game adds customers at the back and serves the customer at the front.

___________________________________________________________________________________________________________________________________


VI.	Algorithms Used

An algorithm is a set of steps that a program follows to do a task. Sweet Nook uses algorithms to manage the customer line, check cake orders, create customers, and update the game.

A. FIFO – First In, First Out
FIFO means the first item added to a queue is the first item removed. In Sweet Nook, the first customer who joins the waiting line must be served first.
•	Enqueue: game.line.push(customer) adds a customer to the end of the line.
•	Dequeue: game.line.shift() removes the first customer from the line.
•	Peek: game.line[0] accesses the first customer without removing them.

B. Linear Search / Order Checking
When a cake is selected, the game checks the customer's requested cakes to find a matching order that has not yet been completed. The program checks the order entries one by one. If it finds a valid match, it marks that order as completed.

C. Array Traversal
Array traversal means visiting array elements one at a time. The game checks customer orders and completion statuses to determine whether all requested cakes have been served. It also processes arrays used for customer lists and visual effects.

D. Random Selection and Shuffling
The game uses random selection to choose customer types, cake orders, and character appearance options. The customer list for a level is also shuffled so that the planned customers can appear in a varied order.

E. Time-Based Updates
The game repeatedly updates the timer, customer patience, movement, and level progress. These updates allow customers to arrive, move, wait, and leave while the game is running.

Together, these algorithms control the order of service and help the game respond to the player's actions.

___________________________________________________________________________________________________________________________________

VII.	Key Functions
Functions are reusable blocks of code that perform specific tasks. Sweet Nook uses functions to organize the program and control different parts of the gameplay.
Function
	Purpose
startGame(isTutorial)	Initializes the game state, opens the gameplay screen, and prepares the tutorial or level customers.
makeCustomer(kind, orders)	Creates a customer object with the customer's information and requested cakes.
buildLevelCustomers(level)	Prepares the planned customer list for a level.
addToLine(spec)	Adds a customer to the end of the waiting line when there is space.
callNext()	Calls the first customer in the waiting line to the counter.
tapLine(position)	Handles a player's selection of a customer in the waiting line.
serveCake(cakeIndex)	Checks the selected cake against the customer's order and updates the order status.
loseLife(message, tauntList)	Reduces the player's lives when a failure condition occurs.
endGame(won)	Ends the current game and displays the result.
awardLevelGems(levelNumber)	Awards gems for completing a level.
openShop(fromScreen)	Opens the accessory shop.
renderShop()	Displays shop items and updates the shop interface.
updateGame(dt)	Updates gameplay elements such as time, customer movement, and patience.
updateHud()	Refreshes the information displayed in the game interface.
showLine()	Displays the customers waiting in the line.
	       

Importance of Functions
Using separate functions makes the code easier to read, understand, check, and update. Each function has a specific responsibility, so the game can perform different operations without placing all the instructions in one large block of code.

The functions listed above are based on the game source code. If a function name or implementation changes in the final version, update this list to match the submitted JavaScript file.
VIII.	How to Run the Game

Sweet Nook is a browser-based game. You can run it locally on your computer by opening its HTML file in a modern web browser.
Project Files
Make sure the project folder contains the following main files:
•	index.html – contains the structure of the game screens and interface.
•	style.css – contains the visual design, colors, layout, and styling.
•	script.js – contains the game logic, data structures, algorithms, and interactions.
Steps to Run the Game
•	Download the project from the group's GitHub repository, or clone the repository to your computer.
•	If you downloaded a ZIP file, locate it and extract the project folder.
•	Open the extracted Sweet Nook folder.
•	Check that index.html, style.css, and script.js are inside the project folder.
•	Double-click index.html. It should open in your default web browser.
•	Click Play on the title screen to begin the game.
Important File Check
The file names in the HTML code must match the actual CSS and JavaScript file names. For example, if index.html links to style.css and script.js, the files must use those exact names and be located in the correct folder.
Troubleshooting
•	If the page has no design, check that the CSS file name and link are correct.
•	If the buttons or gameplay do not work, check that the JavaScript file name and script link are correct.
•	If the game does not open correctly, try using an updated browser such as Google Chrome or Microsoft Edge.
The basic game is designed to run locally and does not require a web server for ordinary use.


___________________________________________________________________________________________________________________________________


IX.	Screenshots of the Game

This section presents screenshots of the actual Sweet Nook game. The screenshots help show the appearance of the game and demonstrate its main screens and features.
      A. Title Screen
       <img width="892" height="454" alt="image" src="https://github.com/user-attachments/assets/b6b871fb-a3c9-4c3a-9ae6-fea7cd938190" />
		  	The opening screen where the player can begin the game

      B. Character Selection Screen
<img width="580" height="299" alt="image" src="https://github.com/user-attachments/assets/91d30670-66fd-448f-98fc-e543e7f6e49e" />
       
		
		The screen where the player customizes the baker's appearance

      C. Main Gameplay Screen
<img width="576" height="294" alt="image" src="https://github.com/user-attachments/assets/8806727f-736b-4049-b603-72edb2c8739a" />
    
	   
	   The bakery screen showing customers, cake orders, and game information.
      
  <img width="538" height="277" alt="image" src="https://github.com/user-attachments/assets/e14ceee2-22eb-48f2-acac-0d8afb33a3f0" />
   
	   
	   The bakery screen showing game level up.

	    D. Game Over Screen
 <img width="568" height="293" alt="image" src="https://github.com/user-attachments/assets/90d4de89-8ac7-4536-97c7-2e22b8b7d145" />
    
	  
	  The screen showing the result after the game ends.

      E. Accessory Shop
<img width="537" height="275" alt="image" src="https://github.com/user-attachments/assets/5d69c9b1-e458-4cdf-b016-cfe0a8bcccff" />
  
	  
	  The shop screen where the player can view, purchase, and equip accessories.
      
<img width="498" height="252" alt="image" src="https://github.com/user-attachments/assets/2cce6264-f6f7-43dd-ae64-2e8dc9c2d976" />
  
	  
	  The baker’s appearance after eqippping the purchased accessories

