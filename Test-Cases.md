Test cases may be accessed from the following link:
[Test Cases](https://docs.google.com/document/d/1vn6c9IsD5AEQeftAwZ1yhgKXMUs9UPUWrW28T6sy-1o/edit?usp=sharing)

**Test Case ID:** 1

**Test Title:** User searches for specific preferences and finds valid results.

**Related Requirements:** 1.2.4.2, 1.2.4.3, 1.2.4.4

**Preconditions:** Every page has advanced searched button, for this reason the only precondition is to be on the website.

| Step No  |  Step Description |  Expected Results | P/F|Comments|
|----------|:-------------|:------|:-----|:-----|
| 1. |Click on "Advanced Search" button on the current page| The advanced search page shall be displayed. If the user is an unregistered user, preferences will be empty. If the user is a registered user, preferences will be filled according ro user's preferences determined on his/her profile page.|-----:|-----:|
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

**Date:** 25.04.2016

| Step No  |  Step Description |  Expected Results | P/F|Comments|
|----------|:-------------|:------|:-----|:-----|
| 1. |Enter minimum value for calorie.| Only meals that exceeds minimum calorie will be shown in search results.|-----:|-----:|
| 2. | Enter maximum value for calorie. Leave minimum value as it be. | Only the meals with calorie amount between minimum and maximum value will be shown. |-----:|-----:|
| 3. | Set range for carbonhydrate, protein and fat. | Results will be filtered with respect to newly set amount ranges. System will AND two or more specification and show shared results. |-----:|-----:|
| 4. | Delete one or more min or max value and leave its value empty. | System will take out deleted values from search filters. |-----:|-----:|
| 5. | Change a value to an abnormal amount. For example 50000 calories minimum. | There should be no results showing. |-----:|-----:|


**Test Case ID:** TC_03_Food_Server_Search

**Test Title:** Search for a food server

**Purpose:** To test if user finds a spesific food server by entering its name as keyword.

**Related Requirements:** 1.1.1 and 1.2.4.1

**Preconditions:** To be on the advanced search section.

**Design:** Ekrem Öztürk

**Date:** 25.04.2016

| Step No  |  Step Description |  Expected Results | P/F|Comments|
|----------|:-------------|:------|:-----|:-----|
| 1. |Open food server section from advanced search window.| Possible filters for food server search should be active. System will only look food server database in search action. |-----:|-----:|
| 2. | Enter name of the food server you want to search. | System will search food server database and bring the result that matches keyword. |-----:|-----:|
| 3. | Enter a strange string most likely doesn't exist as a restaurant name. | There should be no results. |-----:|-----:|


