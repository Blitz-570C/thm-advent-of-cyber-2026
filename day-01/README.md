TryHackMe Advent of Cyber Day01<br>
Topic- User Accounts

<h1>Objectives</h1>
Investigating different user accounts.<br>
Investigating user accountprivileges.<br>
Using Windows Event Viewer Logs to locate and identify suspicious accounts during off-hours

<img width="1907" height="937" alt="IMAGE1" src="https://github.com/user-attachments/assets/4cab5896-e31d-4faf-9412-8b170d4ae894" />
<br>
The instructions(Step3) wants us to look at the Event Viewer Logs. We filtered the logs with the Event ID 4720. As we can see 3 accounts returned. We can investigate each account and see who created the account and the name of the account<br>
<br>
<br>

Step 4 is requesting that we switch the Event ID from 4720 to 4624<br>
Important Note- Instructions specify "Wareville emptied at 18:00 on 30 Nov" and "Mcskidy's own login at 08:00 on 1 Dec happened last night"<br> 

<img width="1910" height="951" alt="IMAGE2" src="https://github.com/user-attachments/assets/2a830889-4194-4dac-ae4f-fe1af0fed4ba" />
<br>
After changing the Event Viewer ID to 4624 the returned accounts provide information about what accounts logged on with the date the user's logged on etc.<br>
<br>

Step 5 requires us to open the Mail and Notice Board, and check for each user's alibis to see if the user has a valid reason for login on in the odd time period.
<br>
With these 2 apps open we can answer our first 2 questions
<br>
<br>
<img width="1888" height="943" alt="IMAGE3" src="https://github.com/user-attachments/assets/d5506915-c5ff-431e-9550-c2f25c72169a" />
<br>
<img width="1893" height="938" alt="IMAGE4" src="https://github.com/user-attachments/assets/d775011c-da49-4582-ba64-437f784d3053" />
<br>
Question1- Vihari<br>
Question2-Buzz<br>
<br>
<br>
The final question is to disable the unwanted user's account that logged in
