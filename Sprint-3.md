# Intended Progress
Our intended progress was to finish up any sprint 2 goals left such as linking activities to categories, making time tracking buttons work so users can keep track of time, and displaying total time. We also planned to finish features for sprint 3 such as the ability to generate a report, the ability for users to create an account and login, and the ability to toggle between days so that users can look back to see where they have spent their time for a particular day.

The buttons that keep track of time were incomplete after sprint 2 so we wanted to be able to get them working for this sprint, as well as create the appropriate number of buttons. We also wanted to be able to display the total time and have it update accordingly based on the state of the button when pressed. We managed to create and display categories for the previous sprint but we could not link an activity to a specific category. We wanted to implement this for sprint 3 so that users could organize their activities more effectively.

The ability to create an account is something we wanted to complete this sprint. The client wanted the program to be able to support multiple users, therefore creating accounts was necessary in order to store different user’s activity appropriately. We also wanted to allow users to be able to log in and see their activities. Finally, we wanted to implement the ability to generate a report so the users can print out a spreadsheet of the time they spend on their daily activities.

# Progress Reflection
For this sprint our main focus was to complete the requirements we intended to accomplish in sprint 2 along with additional functionalities. Completed tasks from sprint 2 include creating categories for activities, as a way to organize activities into groups. Another completed sprint 2 task was to create buttons that keep track of time, save the time to the database, and display the allotted time on the web page.

Some of the features we completed for this sprint was to hide, delete, and edit newly created activities via their icon buttons and save the status to the database. We were also able to successfully use AJAX to refresh contents on our page without having to refresh the page. Another task was to create a page that allowed users to create accounts, which has been completed.

Features we did not complete and are currently working on include saving activity information as a user switches between days, account authentication of newly created user accounts, drag and drop capabilities for activities that are in categories, and creating a home page. 


# Problems Encountered 
Our problems this sprint mostly revolved around getting our Javascript and AJAX code working properly. We had issues getting the screen to not reload after adding a new activity. This was an AJAX problem as we needed the page to refresh in the background after the user adds an activity. We also had issues swapping between days. This was an issue with loading the different day if it had been modified at all, and swapping back and forth between two different days. 

We had a problem with our user model where there were two separate definitions for users. This caused the user login page to not work properly as the two different definitions caused conflicts when they were trying to be updated. This was fortunately solved and ended up working properly after some effort.

Another major issue we had with this sprint was getting some of the JQuery code to function properly. There were no examples online that asked similar questions to what was trying to be solved which caused issues in getting the code to function properly. This caused a major delay in trying to get some integral parts of the project up and running because it took a long time to attempt to fix the JQuery code.

# Projected Progress
The current projected progress we are looking at is finishing up the goals we did not get to for sprint 3, such as the ability to generate a spreadsheet and implementing “drag and drop” between activities and categories. Besides that, we plan to optimize our code and clean it up as currently, our code is somewhat of a mess from the experimentation we have done while learning Rails, HTML, and Javascript. 
Aside from the goals we mentioned earlier, we believe we are mostly finished with the application. We would need to write up some documentation on how the program works, as well as record a general overview of what it does for the final report. 

# Conclusion 
We made a lot more progress than Sprint 2. A lot of the Javascript things that gave us issues in Sprint 2 were resolved which allowed us to make a great deal of progress. Unfortunately, while we did make a good amount of progress, there are still some things that we were not able to finish for this sprint. We still plan on trying to implement incomplete issues in the coming weeks, especially those determined to be of importance to our sponsor. 