Use Case

### Use Case # 1 
 * **Name:** Keep Personal Log
 * **Actors:** Registered Users
 * **Goal:** To see what he/she has consumed, keep track of their nutritional and calorie intake.
 * **Preconditions:**
    * To be logged in.
 * **Steps:**
    * User will click “MyProfile” button.
    * User will click “Personal Log” button.
    * User will click “Add” button.
    * User will enter food type, calorie amount, restaurant and date.
    * User will click “Remove” button.
    * User will choose the entry to remove.
    * User will click “Save” button.
 * **Postconditions:**
    * System will automatically add the new entry.
    * System will delete an entry if “Remove” button is clicked.
    * User will be directed to “Personal Log” page.


### Use Case # 2 
 * **Name:** Searching
 * **Actors:** Unregistered/Registered Users
 * **Goal:**  To search for meals, other users, food servers, menus and the ingredients of a food.
 * **Preconditions:**
    * None
 * **Steps:**
    * User will click "Search" button.
    * User will type keyword(s).
    * User will click "Go" button.
    * System will search all results including the keyword.
    * System will apply filter by default.
    * User will see all meals, users, food servers, menus and ingredients includes the keyword.
    * User will click keyword box.
    * User will delete or add a keyword.
    * System will narrow or widen results if keywords change.
    * User will see narrowed or widened results.
    * User will click on a result.
    * System will go to the result's page if clicked.
 * **Postconditions:**
    * System will kill the search process if user clicks a result.


### Use Case # 3 
 * **Name:** Filtering --Advanced Search mi desek
 * **Actors:** Registered Users
 * **Goal:**  To filter the search based on user's priorities.
 * **Preconditions:**
    * User shall be registered and logged in.
    * User shall specified his/her preferences on his/her profile page.
 * **Steps:**
    * User will do searching.  ---enter text into search box --click "Search" button
    * System will apply filter by default.
    * User will see filtered results.
    * User will uncheck "Filter" checkbox.
    * System will do the search again without filters.
 * **Postconditions:**
    * Results will remain unfiltered.  ---System will return filtered results based on his/her preferences and restrictions.

### Use Case # 5 
 * **Name:** Add a Menu
 * **Actors:** Food Servers
 * **Goal:**  To upload the menu to the system.
 * **Preconditions:**
    * User shall be registered and logged in.
 * **Steps:**
    * User will click "My Profile" button.
    * User will click "Add Menu" button.
    * User will enter the name of menu item.
    * User will enter the description of menu item
    * User will add tags for related menu item.
    * User will click to adding recepie page for related menu item.
    * User will enter the ingredients in the recepie and enter their amount.
    * User will be able to photo if he/she wants.
    * User should repeat these steps for each menu item.
    * User should also enter the price of each menu item.
 * **Postconditions:**
    * System will calculate the nutrients according to ingredients and their amount at recepie page.
    * System will store menu with each menu item's tags, desciption, calculated nutrients in database.

### Use Case # 6 
 * **Name:** Change Preferences
 * **Actors:** Registered Users
 * **Goal:**  To change food preferences.
 * **Preconditions:**
    * User shall registered and log in.
 * **Steps:**
    * User will click "My Profile" button.
    * User will click "Preferences" button.
    * User will write the name of new tag to add a new preference.
    * User will click add button.
    * User will click remove button a specific tag from his/her preferences to remove that tag.
    * User will click save button.
 * **Postconditions:**
    * System will add the new tag after save button is clicked.
    * System will remove the tag whose remove button is clicked after save button is clicked.

### Use Case # 7 
 * **Name:** Change Daily Calorie Limit
 * **Actors:** Registered Users
 * **Goal:**  To change daily calorie limit at profile page.
 * **Preconditions:**
    * User shall be registered and logged in.
 * **Steps:**
    * User will click "My Profile" section.
    * User will click "Change Daily Calorie Limit" button.
    * User will enter the new daily calorie limit.
    * User will click Save button.
 * **Postconditions:**
    * System update the daily calory limit of related user in database.

### Use Case # 8 
 * **Name:** Follow an User
 * **Actors:** Registered Users
 * **Goal:** To add following relation
 * **Preconditions:**
    * User shall be registered and logged in.
    * There shall be another user to follow.
 * **Steps:**
    * User will search for another user at serach part.
    * User will choose the one to follow.
    * User will click "Follow" for the user he/she would like to follow.
 * **Postconditions:**
    * System will keep this relationship.
    * System will provide these users to see each other's profile pages.

### Use Case # 9 
 * **Name:** Follow a Food Server
 * **Actors:** Registered Users
 * **Goal:** To add following relation
 * **Preconditions:**
    * User shall be registered and logged in.
    * There shall be another user to follow.
 * **Steps:**
    * User will search for food server at serach part.
    * User will choose the one to follow.
    * User will click "Follow" for the user he/she would like to follow.
 * **Postconditions:**
    * System will keep this relationship.
    * System will provide these users to see each other's profile pages.

### Use Case # 10
 * **Name:** Activity required to burn calorie intake
 * **Actors:** Registered Users
 * **Goal:** To be able to know how much of a sort of activity is required to burn the calories taken.
 * **Preconditions:**
    * To be logged in
    * Having added a meal
 * **Steps:**
    * User will click “My Profile” button.
    * User will click “Personal Log” button.
    * User will see a summary of activities along meals.
    * User will click on a past meal.
    * User will see details of activities required to burn the calories.
    * User will click back
 * **Postconditions:**
    * User will be directed to “Personal Log” page.

### Use Case # 11 
 * **Name:** Tagging other users to a consumed meal 
 * **Actors:** Registered Users
 * **Goal:** To indicate that the user had the meal with tagged users
 * **Preconditions:**
    * To be logged in.
 * **Steps:**
    * User will search for a meal
    * User will choose the meal consumed
    * User clicks "Eat-in" button
    * User clicks on field "I ate with..."
    * User starts typing user's name
    * A list of associated users show up
    * User chooses people from the list
    * User clicks "Send" button
 * **Postconditions:**
    * Meal gets added to user's personal log
    * User will be directed to previous page

### Use Case # 15
* **Name:** Commenting on food and food servers
* **Actors:** Registered users
* **Goal:** To comment on a food or food server
* **Preconditions:**
   * User shall be registered and logged in to the system
* **Steps:**
   * User opens the food or food server post he/she wants to comment
   * User clicks the commet button.
   * User writes his/her commment.
   * User clicks the save button.
   * Comments of the post gets updated by the system
* **Postconditions:**
   * System shows the updated commments of the post.

### USE CASE #16

* **Name** : Log in 
* **Description** : This Use case describes how registered user get login into the system.  
* **Actors** : Any user   
* **Goal** : The registered user logs in to authenticate his or her role in the system.    
* **Precondition** : A user account has been created for the user before. 
* **Postconditions** :
   * If email and password both entered correct, user will be logged in to the system, and can access his or her profile.    
   * If any of email or password doesn't match, user will be notified that entered email or password is wrong and system state us unchanged.
 