![](https://github.com/AmitCohens/Ting-Global/blob/master/wiki_images/use%20case.png)

# Use case templates
## 1. Login.
Brief Description – User login to the system in order to use it.
Actors – Users, Admin.
Preconditions – Sign up.

Basic flow:
1. User enter phone number.
2. Check if in DB.
3. System sends SMS to the User’s phone to verify.
4. User enter the code received.
5. Logged in.
Alternate flows –
1. If not in DB -> go to Sign up screen.
2. Code entered Is incorrect -> 2 options: Sign up screen or Send
another code.
Exception flows – None.
Post conditions - Logged in to the system.

## 2. Show profile.
Brief Description – User can see his profile and edit it as he wish.
Actors – Users, Admin.
Preconditions – Login.

Basic flow:
1. User clicks on “Profile” button.
2. System fetch the user’s profile
from DB and showing it.
Alternate flows –
1. If not logged in -> go to Login
page.
Exception flows – None.
Post conditions - User can edit his
profile.

## 3. Join challenge.
Brief Description – User can join an existing challenge.
Actors – Users.
Preconditions – Login.

Basic flow:
1. User clicks on “Join challenge” button.
2. System gets all the available challenges from
DB.
3. User chooses which challenge he wish to join.
4. System add the user to the selected
challenge.
5. User has joined the challenge.
Alternate flows –
1. No available challenges -> option to go to
“Create challenge” screen.
Exception flows – None.
Post conditions - User joined a challenge

## 4. Challenge.
Brief Description – User enters the challenge to play or to chat.
Actors – Users.
Preconditions – Login, Join challenge.

Basic flow:
1. User click on “Challenges” button.
2. System gets all joined challenges for the user from DB.
3. User chooses which challenge he wish to enter.
4. System opens the challenge’s chat.
5. User can continue his challenge.
Alternate flows –
1. If user hasn’t joined any challenge yet -> go to “Join” or
“Create” screen.
Exception flows – None.
Post conditions - User can continue play in his challenge.