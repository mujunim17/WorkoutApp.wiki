Flow Diagrams

# Login Page

>* Team Member(s): Mujuni

Feature(s): 
>* The user will be able to sign up for an account
>* The user will be able to log-in after completing sign up 

Scenario(s):
>* 1. User completes account creation, adding a username, password, and method of contact. They will then be sent to the character creation screen

>* 2. User forgot password. Can click forgot password button and be sent to forget password page.

>* 3. User already has an account so they log in instead. User will then be sent to the home page

Data Required:
>* Email Address
>* Password

Login Page Actions:
>* User can enter their username and password to gain access to account
>* User can hit forget password to create new password and retrieve account
>* User can sign up and enter their personal information (username, email address or phone number, etc.)
>* User can create a new account at login page

System Actions/Reactions:
>* When login page loads up, system will display a text box, where user can enter email address and password. 
>* System confirms the login and user is sent to home page
>* System displays an error dialog if the login was unsuccessful
>* System displays forgot password prompt where 

# Workout Page 
>* Team Member(s): Mujuni

Feature(s):
>* The user will be able to choose workouts based on different muscle groupings via dropdown list 
>* The user will be able to keep track of what workouts they've done
>* The user will be able to input the weight, number of sets and reps 


Scenario(s):
>* 1. If the user does not select/ write at least one exercise, they are prompted with an error
>* 2. users choose certain exercises specific to the selected muscle group they chose. Will then be asked the weight and how many reps/sets were done

Data required:
>* information on each muscle group (arms, legs, chest, etc.)



Workout Page Actions:
>* users can select any muscle groups
>* users can select what workouts they'd like to do
>* users can choose what level of intensity they did the workout
>* users can check and see what previous workouts they completed
>* users can input how many sets and reps of the weight they choose

System Actions/Reactions:
>* System displays multiple text boxes with each muscle group in them
>* After muscle is selected from muscle group, the system produces a text field where users enter exercise information (weight, reps, sets)
>* System displays text box with error if user fails to enter anything in exercise text field
>* System returns to home page if user hits the previous button



# Home Page 
>* Team Member(s): Ryan 

Feature(s): 
>* the user will be able to see your character as it grows in size 
>* the user will be able to see the character they created 
>* the user will be able to see how much their character has grown

Scenario(s): 
>* 1. User selects the workout button, this opens the workout page. 
>* 2. User selects the versus button, this opens the versus page. 
>* 3. User selects the customize button, this opens the customize page. 
>* 4. User selects the drawer, this drops down a drawer that allows them to go to settings, privacy, user info, etc. 
>* 5. User doesn’t select anything, page waits for them to select an option. 
>* 6. User selects area not indicated to go anywhere, stays on home page until another area is selected. 

Data Required: 
>* Login for the user, given on the login page.
>* Information on the character that they are using and its size 

Drawer Actions: 
>* Allows the user to look at settings, allows them to log out, allows them to look at their profile, and more things we want to add as we figure it out.



# Battle Page 
>* Team Member(s): Ryan 

Feature(s): 
>* The user will be able to compete against CPU characters 
>* The user will be able to see if he has won or lost 

Scenario(s): 
>* 1. The user chooses an opponent to fight, this tracks the users data and calculates if they would win against the AI. 
>* 2. User selects an area without a button, this does nothing and they can continue to look for a battle. 
>* 3. The user does nothing, they stay on that screen until they choose to do something. 

Data Required: 
>* Workout information, allows calculations to find out how strong the character gets. 
>* Currency information, so if they win we can add more for more/new customization. 
>* Information on the different CPU characters or opponents they would face 



# Character Customization Screen 
>* Team Member(s): Ryan 

Feature(s): 
>* The user will be able to create their own unique character. 
>* The character can be further customized using currency won from battles. 

Scenario(s): 

>* 1. The user chooses a new character to play as and it is set as their character with any customizations from the previous character still attached. 
>* 2. User selects a cosmetic and can afford it, they are prompted if they want to buy it for a certain price and if they say yes, they receive it and can apply it; fi they say no it goes back to normal screen. 
>* 3. User selects a cosmetic and can’t afford it, they are prompted that they can’t afford it and to “get good” then returned to the cosmetic screen. 
>* 4. User selects the back button, they go back to the home screen. 
>* 5. The user selects a customization they already own, this equips the item and is shown anywhere the character is shown. 

Data Required: 
>* Customization information, remembering what the user can use and has previously bought. 
>* Currency information, being able to see if the user can afford an item and how much is left after.  

Customization Page Actions 
>* Selecting an item the user owns can equip.
>* Selecting an item the user can buy and afford. 
>* Selecting an item the user cannot afford.
>* Selecting the back button.



# Previous Workout Page 
>* Team Member(s): Ryan 

Feature(s): 
>* The user can look back at previous workouts to see what exercises they’ve done, on what days. 
>* The user can see workouts based on certain muscle groups. 

Scenario(s): 
>* 1. The user chooses a previous workout where they will see all the information they previously inputted including exercise, weight, reps, time, intensity based on exercise. 
>* 2. User selects a muscle group, this shows the workouts they have inputted for the muscle group. 
>* 3. User selects a blank area which does nothing and nothing changes until something else is selected. 
>* 4. User selects the back button, they go back to the workout screen. 

Data Required: 
>* Previous information the user inputted, exercises with its own information. 
>* Information about the workouts the user inputted like muscle groups.  

Customization Page Actions 
>* Selecting a previous workout. 
>* Selecting a muscle group. 
>* Selecting the back button. 



# Flow Diagram
Team member(s): Slavic + rest

![Flowchart](https://user-images.githubusercontent.com/122915349/216209838-14b6ff5d-87df-48ab-bb2c-ef205932ce97.jpg)

Team member(s): Sawyer

<img width="732" alt="Prototype Diagrams PNG" src="https://user-images.githubusercontent.com/122830570/218824488-9126a67d-7707-4c39-a1e2-a678bf60270e.png">



