## [UID] User Story Template

Step N + 0:  
Step N + 1:  
Step N + 2:  
Step N + 3:  
Step N + 4:  
Step N + 5:  
Step N + 6:  
Step N + 7:  
Step N + 8:  
Step N + 9:  


## [009] As a user, I want to be able to log in to the app so I can use my account.

> this will rely on you having an account  

Step N + 0: Navigate to Login page  
Step N + 1: Log in with previously used credentials  
Step N + 2: Be brought to Main Page of the app  

## [018] As a user, I should be able to logout of my account  
Step N + 0: On "Account" page and be logged in  
Step N + 1: Click on Logout button that renders on bottom of page  
Step N + 2: I am brought to the log in screen and logged out of my account  

## [022] As a user, I want to see a log in page so I can log in to the app.

Step N + 0: Load the app  
Step N + 1: Splash Screen loads  
Step N + 2: Login page renders input fields:  
* Email  
* Password   

Step N + 3: Login Page renders Login button  


## [023] As a user, I want a main page that can navigate to the rest of the pages

Step N + 0: Navigate to Main Page  
Step N + 1: Render icons at bottom of screen:  
* Book icon [to collection]  
* 'Take Photo' button  
* empty icon on bottom right  

Step N + 2: Press leftmost [book] icon to navigate to collection page  
Step N + 3: Press middle icon to take a picture    
Step N + 4: Press rightmost icon to navigate to account page  


## [024] As a user, I want to see if I tried to confirm my password and entered the password wrong.

Step N + 0: Navigate to registration page  
Step N + 1: Enter input information:

> Username: testaccount  
> Email: test@example.com  
> Password: examplePassword  
> Confirm Password: examplePass  

Step N + 2: Press Sign Up button  
Step N + 3: Error message 'Passwords do not match' appear above Sign Up button  
Step N + 4: Change Confirm Password to '*examplePassword*'  
Step N + 5: Press Sign Up button  
Step N + 6: Show alert that you sign up  


## [025] As a user, I want to see a registration page so I can create an account for the app.

Step N + 0: Load the app  
Step N + 1: Splash Screen loads  
Step N + 2: Login page renders 'Don't Have an account? Register here'  
Step N + 3: 'Register here' is primary color, indicating a link  
Step N + 4: Click 'Register here'  
Step N + 5: Registration page renders input fields:  
* Username  
* Email  
* Password  
* Confirm Password  

Step N + 6: Registration page renders Sign Up button  


## [028] As a user, I want to make sure my email and password is correctly passed to the app so I can later log in

Step N + 0: Navigate to registration page  
Step N + 1: Sign up using:  

> Username: testaccount  
> Email: test@example.com  
> Password: examplePassword  
> Confirm Password: examplePassword  

Step N + 2: Check Firestore for username 'testaccount' with email 'test@example.com'  
Step N + 3: Account has been created, as it does show up in Cloud Firestore  
Step N + 4: Press Alert button for verifying email  
Step N + 5: Click 'Log in' highlighted with the primary color at the bottom of the screen  
Step N + 6: Use previously created credentials in input fields  
Step N + 7: Press Login button  
Step N + 8: Be brought to main page  


## [031] As a user, I should be able to verify my account through an automated email sent to me after registration.

Step N + 0: Navigate to registration page  
Step N + 1: Sign up using personal email  
Step N + 2: Check email  
Step N + 3: Received verification email:  
> From: Spot Team  
> 
> Hello,  
> Follow this link to verify your email address.  
> [ verification link ]  
> If you didn’t ask to verify this address, you can ignore this email.  
>   
> Thanks,  
> Your project-619570392299 team  

Step N + 4: Click verification email  
Step N + 5: Navigate to Log in page  
Step N + 6: Log in using previous credentials  

## [032] As a user, I want to be able to view the account page

Step N + 0: Be on Main Page  
Step N + 1: Bottom right should render a button  
Step N + 2: Click on button  
Step N + 3: You should be on account page, seen by the "Account" heading at the top  
Step N + 4: When I load page, my profile picture appears on top, logout button on bottom  
Step N + 5: I click on the back button, it brings me back to main page  

