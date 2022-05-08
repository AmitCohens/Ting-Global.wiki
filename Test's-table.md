Pass/Fail	Actual-results	Expected-results	Test-Data	Test-Steps	Pre-Condition	Test Description	Test id
		Log-in failed, the number is too short.	555555	"-Open the app
-Enter phone number
-Press Login"	Registered user	Login test 1	1
		Login passed, app navigates to Home page.	972501234567	"-Open the app
-Enter phone number
-Press Login"	Registered user	Login test 2	2
		-The app sends SMS to phoneNum to verify.	"Firstname: gad
Lastname: shrim
Phone-num: 0526577695"	"-Press on Sign up
-Enter details
-Press submit"	Proper cell phone number	Sign up test	3
		-The app opens the profile page of the user.	-	-Press on Profile button	Logged-in user	Profile button test	4
		-The app opens the achievements page.	-	-Press on achievements button	Logged-in user	Achievements button test	5
		"-User joins the challenge and able to open it.
-Challenge added to “My challenges” of the user."	-	"-User finds challenge he wish to join
-Press on the join button"	Logged-in user	Join challenge test 1	6
		"-Message sent to the challenge group.
-Everyone else can see the message."	"Hello world”	"-Tap on text window
-Write message
-Press send"	"-Logged-in user
-Open challenge"	Send message test	7
		-Challenge full / can’t be joined anymore, therefore the app sends an appropriate message to the user.	-	"-User finds challenge he wish to join
-Press on the join button"	Logged-in user	Join challenge test 2	8
		the comment send	“this is amazing”	"-Scroll feed
-Tap on feed
-press on comment"	-Logged-in user	comment on feed	9
		Profile picture updating to the new uploaded one.	-	"-Press “Change profile picture” in profile view
-Choose picture from phone’s storage"	-Logged-in user	Change profile picture	10