## Program Organization
### System Context Diagram
<p align="center">
  <img src="https://i.imgur.com/LRTguTU.jpg" alt="Context" width="900" height="700">
</p>

Our system context diagram shows the relationship between our overall system and our users and the interactions between them. At the highest level, a user of our app would interact with it by using it to take pictures of dogs and view their dog collection. The Dog Classification System is what houses all of our software, such as our mobile application and the server we use to transfer data to/from that mobile app. Our database system will store all of the data that our app needs to show users, such as their account information and dog collection.

### System Container Diagram
<p align="center">
  <img src="https://i.imgur.com/NSdMhDD.jpg" alt="Container" width="900" height="700">
</p>

Our system container diagram gives a deeper look at our Dog Classification System and its inner containers. Our system hosts both our Spot mobile app and our backend server that works on classifying images as well as communicating with the database as well as our APIs, such as the Wikipedia API and the Petfinder API. 

### System Component Diagram
<p align="center">
  <img src="https://i.imgur.com/eSsD8tF.jpg" alt="Component" width="900" height="700">
</p>

Our system component diagram takes the deepest look into our system by splitting it up into its most vital components. First we see the mobile app, which will allow users to interact with our dog classification system, hosted on our backend server. The mobile app will communicate to our server through API calls and interact with the appropriate controller for the task it is attempting to do. These controllers will then refer to their respective models in order to get/send the information necessary to follow through with the request. These models will then communicate with either the database system or our external APIs (Wikipedia & Petfinder) to get/send the information necessary, and then send it all back up to the mobile app for users to view. 

Component                | Requirement ID 
------------             | -------------
User Controller          | 4 5 6 7 11
Breeds Controller        | 4 5
Machine Learning Model   | 15 16
User Model               | 4 5 
Breeds Model             | 4 5 20
Database System          | 4 6 7 11 20
Wikipedia API            | 4
PetFinder API            | 4

## Code Design (UML Diagram)
<p align="center">
  <img src="https://i.imgur.com/HF9qwGk.png" alt="UML" width="900" height="700">
</p>

Class                    | Requirement ID  
------------             | -------------
Splash Page              | 0 1
Login Page               | 1 11
Sign Up Page             | 6 7 8 9 
Main Page                | 11 12
Pokedex                  | 19  
Account Page             | 
Camera Popup             | 13 14 15
Breed Page               | 18 
Confirm Breed Popup      | 16 17 18

## Data Design
### Database ER Diagram
<p align="center">
  <img src="https://i.imgur.com/Uc95ozg.jpg" alt="ERD" width="900" height="700">
</p>

## Business Rules
insert shit here

## User Interface Design
Click [here](https://www.figma.com/proto/NCPt5b6yBtPeFukML75Z1W/SPOT-App?node-id=66%3A0&scaling=scale-down) to try our prototype demo!

<p align="center">
  <img src="https://i.imgur.com/qwmLKdX.png" alt="wireframe" width="900" height="700">
</p>


### Splash
<p align="center">
  <img src="https://i.imgur.com/bUPZ80e.jpg" alt="splash" width="300" height="600">
</p>

### Login Screen
<p align="center">
  <img src="https://i.imgur.com/HfQzB7o.jpg" alt="login" width="300" height="600">
</p>

### Registration Screen
<p align="center">
  <img src="https://i.imgur.com/YyXBtsg.jpg" alt="registration" width="300" height="600">
</p>

### Email Verification Pop-up
<p align="center">
  <img src="https://i.imgur.com/6o9prIE.jpg" alt="verify" width="300" height="600">
</p>

### Main Screen (Camera)
<p align="center">
  <img src="https://i.imgur.com/wEPHXLl.jpg" alt="main" width="300" height="600">
</p>

### Camera (After Picture Taken)
<p align="center">
  <img src="https://i.imgur.com/OLSqsKC.jpg" alt="camera" width="300" height="600">
</p>

### Collection Screen
<p align="center">
  <img src="https://i.imgur.com/dr0IQ90.jpg" alt="collection" width="300" height="600">
</p>

### Breed Info Screen
<p align="center">
  <img src="https://i.imgur.com/0Fma9tX.jpg" alt="breed info" width="300" height="600">
</p>

### Nearby Shelters Feature
<p align="center">
  <img src="https://i.imgur.com/SGReXoS.jpg" alt="shelters" width="300" height="600">
</p>

### User Account Screen
<p align="center">
  <img src="https://i.imgur.com/IOeQwuq.jpg" alt="account" width="300" height="600">
</p>

## Resource Management

## Security

## Performance

## Scalability

## Interoperability

## Internationalization/Localization

## Input/Output

## Error Processing

## Fault Tolerance

## Architectural Feasibility

## Overengineering

## Build-vs-Buy Decisions

## Reuse

## Change Strategy

## Extra System Diagram (Including Libraries)
![Extra](https://i.imgur.com/B2a9uWC.jpg)
