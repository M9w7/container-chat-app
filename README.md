# Community

## Members
Michael Weber, mw236, 40426  
Niklas Führer, nf046, 41890  
Tim Burkei, tb169, 42369  
Jonathan Quantius, jq006, 42119  
Moritz Renner, mr214, 42368  
Eric Bernet, eb076, 42037  

## Description
Our project is about developing chat messenger application designed for seamless and real-time communication. The app features a user-friendly interface and cross-platform compatibility.

## Production App
Three repos need to be cloned for the project to run. You will also need to have a recent version of Docker running on the devices.

### Backend
`git clone https://gitlab.mi.hdm-stuttgart.de/mwa/ss24/community/backend.git `

### Frontend
`git clone https://gitlab.mi.hdm-stuttgart.de/mwa/ss24/community/frontend.git`

### .env files
The appropriate .env file must then be added to the backend repo. Otherwise the project will not start.

###
`docker-compose up --build`

## Login
Open http://localhost:4200/  

Testuser:  
**user:** examplemail1234@existiert.net  
**password:** 123qwerT!

Testuser without friends:  
**user:** OhneFriendsMessages@trashmail.de  
**password:** 123456Qw!

## Testing
### Frontend
Please note that Cypress must be installed for the test to run correctly and Docker, frontend and backend must be running. 

To start the E2E tests in the frontend:
1. execute the command: `npm run e2etest` in the terminal
2. Select the E2E testing window in Cypress
3. Select a browser in which the test should run
4. Under Specs E2E-TEST's you will find both tests for the frontend

To start the frontend component tests:
1. ...

With this test the action-button.component and profile-status.component is being tested

### Backend
Please note that the Docker container must be running.  

#### Sockets
To start the unit test for the sockets, simply enter `npm run testsockets` in the terminal. 

#### API
With this test the chat component is being tested.  
To start E2E and unit tests in the backend run: `npm test`

## Notes
