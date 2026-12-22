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
The final question is to disable the unwanted user's account that logged in<br>
Important Notes<br>
Wareville emptied on Nov 30 at 18:00 so any logins after that is worth investigating<br>
We have 4 logins after the given time above that we can mark as suspicious<br>
<br>
<br>
<img width="942" height="935" alt="IMAGE5" src="https://github.com/user-attachments/assets/5a13dd41-152b-460b-a1fc-4d481fc731cd" />
<br>
As we can see, this login was from vihari. What does her alibi say?
<br>
<br>
<img width="938" height="930" alt="IMAGE6" src="https://github.com/user-attachments/assets/876a9dd7-36ef-4618-ac7e-40ec5206f717" />
<br>
The user named vihari said herself that the administrator account should only be used for legitimate reasons. But a key piece of evidence can be found inside of the mail<br>
<img width="950" height="907" alt="MAIL" src="https://github.com/user-attachments/assets/734fb91c-b5fd-4775-8851-12be0d6ce55f" />
<br>
<br>
In the mail congratulating Vihari for employee of the month we can see that the mail says she will be logging in remotely from time to time over the holidays, which explains why there was a remote login from Vihari. And we can see she logged into the account to make the account for the new intern called Buzz so that rules out Vihari
<br>
<br>
The next suspect on the list is the account named svc_backup. What does the notice board say about this?
<img width="942" height="943" alt="IMAGE7" src="https://github.com/user-attachments/assets/733aa23c-5352-4b78-ac74-a28735e8d9ce" />
<br>
<img width="937" height="947" alt="IMAGE8" src="https://github.com/user-attachments/assets/a7e54f04-d6d2-4ebc-854e-bf2ffb9add7e" />
<br>
It says here that the systems do a routine backup at 2AM, which matches the time this account was active in the Event Viewer Logs. Lets go on to the next suspect
<br>
<br>
<img width="948" height="902" alt="phis" src="https://github.com/user-attachments/assets/0e56d033-0af4-43cd-8bf4-44b40c3c086b" />
<br>
While scrolling through the emails, we can see this suspicious email. we can decare this as a phising email based of a few notes<br>
1-The sense of urgency in the email<br>
2-Sounds too good to be true<br>
<br>
Out of the pool of 3 suspects we made earlier we have 1 left, the user called betti_user. Based of the suspicious login period 2 remain. one of those logins belong to us. We can see that in the Event Viewer Logs<br>
<img width="950" height="940" alt="IMAGE9_Own_LOGIN" src="https://github.com/user-attachments/assets/93a0d6c6-5f35-40b3-8564-852eb4805474" />
<br>
<br>
So that means there is only one login left outisde of the normal login times<br>
<img width="941" height="933" alt="IMAGE10" src="https://github.com/user-attachments/assets/5f28b259-3035-42d7-bc77-bfbdc8c1878a" />
<br>
<br>
The user called betti_user logged in outside of the normal times. And keep in mind the message on the notice board said that the administrator account should only be used for emergencies. If we look to which groups the different users belong to, we can learn this about the account betti_user<br>
<img width="947" height="907" alt="bonusi" src="https://github.com/user-attachments/assets/5a869f35-9d47-4109-abb9-b25fd2dd3df6" />
<br>
<img width="946" height="927" alt="IMAGE11" src="https://github.com/user-attachments/assets/b5fe7963-20f7-43e1-8201-edd29c1635bd" />
<br>
<br>
We can see that betti_user is part of the administrator group. The user logged in outside of normal login hours and the activity violates what the Vihari's message on the notice board said. Let's disbale the user betti_user<br>
<img width="936" height="903" alt="IMAGE12_SUCCESS" src="https://github.com/user-attachments/assets/405527bb-414e-4211-9141-9ab135b0df6f" />
<br> 
<br>
When we disable the account, we recieve the flag for this room, so that means the user betti_user was the suspicious user
<br>
<br>
<br>
<h1>BONUS QUESTION</h1>
<br>
We are asked to look around the room and see how the user could have logged in
<br>
During the user investigation we never checked the recycle bin
<br>
<img width="748" height="370" alt="B1" src="https://github.com/user-attachments/assets/dabae2a0-3dde-4fde-a52a-7f35860ba950" />
<br>
We can see there is 3 .txt filesinside the recycle bin. What do they say?
<br>
<img width="752" height="376" alt="B1 5" src="https://github.com/user-attachments/assets/9db82978-59d7-4598-8e7f-f8dbc06f36ac" />
<br>
<img width="751" height="371" alt="B2" src="https://github.com/user-attachments/assets/8f597a3e-3b4c-4075-8722-abd96d821779" />
<br>
<img width="751" height="376" alt="B3" src="https://github.com/user-attachments/assets/e78136d6-1a52-45d2-8d4d-dc40f3b8dcca" />
<br>
<br>
Problem found. In the last .txt file we can see the new intern Buzz never changed the password to the administrator account so it was left with its default password<br>
The problem with a default password is that it can be guessed too easily
