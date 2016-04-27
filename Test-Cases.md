Test cases may be accessed from the following link:
[Test Cases](https://docs.google.com/document/d/1vn6c9IsD5AEQeftAwZ1yhgKXMUs9UPUWrW28T6sy-1o/edit?usp=sharing)

**Test Case ID:** TC_1_Search_for_Preference

**Test Title:** User searches for specific preferences and finds valid results.

**Purpose:** To test if preferences work correctly in advanced search.

**Related Requirements:** 1.2.4.2, 1.2.4.3, 1.2.4.4

**Designed:** Behiye Avcı

**Tester:** Noor Ahmad

**Preconditions:** Every page has advanced searched button, for this reason the only precondition is to be on the website.

| Step No  |  Step Description |  Expected Results | P/F|Comments|
|----------|:-------------|:------|:-----|:-----|
| 1. |Click on "Advanced Search" button on the current page| The advanced search page shall be displayed. If the user is an unregistered user, preferences will be empty. If the user is a registered user, preferences will be filled according to user's preferences determined on his/her profile page.|-----:|-----:|
| 2. | Add included ingredients|In the included ingredients part of advanced search page, desired ingredients should be entered.|-----:|-----:|
| 3. | Remove included ingredients|In the included ingredients part of advanced search page, selected ingredients should be removed.|-----:|-----:|
| 4. | Add excluded ingredients|In the excluded ingredients part of advanced search page, desired ingredients should be entered.|-----:|-----:|
| 5. | Remove excluded ingredients|In the excluded ingredients part of advanced search page, selected ingredients should be removed.|-----:|-----:|
| 6. | Click "Search" button.|The results should be listed based on specified included and excluded ingredients. The resulting list should be sorted based on popularity.|-----:|-----:|
  
**Test Case ID:** TC_02_Range_Set

**Test Title:** Calorie and ingredients range setting in advanced search.

**Purpose:** To test if min and max range properties filter search results.

**Related Requirements:** 1.2.4.2

**Preconditions:** To be on the advanced search section.

**Design:** Ekrem Öztürk

**Tester:** Emre Ün

**Date:** 25.04.2016

| Step No  |  Step Description |  Expected Results | P/F|Comments|
|----------|:-------------|:------|:-----|:-----|
| 1. |Enter minimum value for calorie.| Only meals that exceeds minimum calorie shall be shown in search results.|-----:|-----:|
| 2. | Enter maximum value for calorie. Leave minimum value as it be. | Maximum calorie amount filter shall be added. Only the meals with calorie amount between minimum and maximum value shall be shown. |-----:|-----:|
| 3. | Set range for carbonhydrate, protein and fat. | Results will be filtered with respect to newly set amount ranges. System shall AND two or more range specification and show shared results. |-----:|-----:|
| 4. | Delete one or more min or max value and leave its value empty. | System will take out deleted values from search filters. |-----:|-----:|
| 5. | Change a value to an abnormal amount. For example 50000 calories minimum. | There should be no results showing. |-----:|-----:|


**Test Case ID:** TC_03_Food_Server_Search

**Test Title:** Search for a food server

**Purpose:** To test if user finds a specific food server by entering its name as keyword.

**Related Requirements:** 1.1.1 and 1.2.4.1

**Preconditions:** To be on the advanced search section.

**Design:** Ekrem Öztürk

**Tester:** Behiye Avcı

**Date:** 25.04.2016

| Step No  |  Step Description |  Expected Results | P/F|Comments|
|----------|:-------------|:------|:-----|:-----|
| 1. |Open food server section from advanced search window.| Possible filters for food server search shall be displayed. System shall only look food server database in search action. |-----:|-----:|
| 2. | Enter name of the food server you want to search. | System shall search food server database and bring the result that matches keyword. |-----:|-----:|
| 3. | Enter a strange string most likely doesn't exist as a restaurant name. | There should be no results. |-----:|-----:|

**Test Case ID:** TC_4_Search_for_Diet

**Test Title:** User searches for specific diet and finds valid results.

**Purpose:** To test if preferences work correctly in advanced search.

**Related Requirements:** 1.2.4.2

**Designed:** Behiye Avcı

**Tester:** Safa Andaç

**Preconditions:** Every page has advanced searched button, for this reason the only precondition is to be on the website.

| Step No  |  Step Description |  Expected Results | P/F|Comments|
|----------|:-------------|:------|:-----|:-----|
| 1. |Click on "Advanced Search" button on the current page| The advanced search page shall be displayed. If the user is an unregistered user, no diet will be selected on diet part of advanced search page. If the user is a registered user, a specific diet will be selected according to user's diet determined on his/her profile page.|-----:|-----:|
| 2. | Choose Diet|Choose one of the diets from Vegan, Vegetarian, Paleo, Gluten Intolerance, Celiac Disase, Lactose Intolerance. If user is a registered user, he/she can change his/her default diet preference.|-----:|-----:|
| 3. | Click "Search" button.|The results should be listed based on specified diet. The resulting list should be sorted based on popularity.|-----:|-----:|


**Test Case ID:** TC_5_Share_Foods_On_Facebook/Twitter

**Test Title:** User shares food on facebook/twitter.

**Purpose:** To test whether user can share foods on twitter/facebook or not.

**Related Requirements:** 1.2.3.4

**Designed:** Muharrem Yeşilyurt

**Tester:** Sinem Dalkılıç

**Preconditions:** User shall be registered and be on the consumed foods section.Also user shall have some consumed foods.

| Step No  |  Step Description |  Expected Results | P/F|Comments|
|----------|:-------------|:------|:-----|:-----|
| 1. | Click "consumed foods" button on the profil page.| The logs of consumed foods shall be shown.|-----:|-----:|
| 2. | Mark the desired food for sharing. | Food shall be marked and share icon shall be visible. |-----:|-----:|
| 3. | Click share icon. | Facebook and Twitter options shall be shown as an alertdialog. |-----:|-----:|
| 4. | Select Twitter or Facebook. |User shall be in selected app with sharing a new post including our web site link related to consumed food. User can add some comments about the foods.|-----:|-----:|
| 5. | Click share button.| Consumed food shared on facebook/twitter.|-----:|-----:|


**Test Case ID:** TC_6_Check_Eat

**Test Title:** Check eat

**Purpose:** To test whether user can check-eat a meal or not.

**Related Requirements:** 1.2.3.10

**Designed:** Muharrem Yeşilyurt

**Tester:** Kaan Uzdoğan

**Preconditions:** User shall be registered and be on the meal page.

| Step No  |  Step Description |  Expected Results | P/F|Comments|
|----------|:-------------|:------|:-----|:-----|
| 1. | Click the "Check-eat" button.| There shall be a message on the screen "Meal has been added succesfully" and the meal shall be added consumed foods log.|-----:|-----:|

