# Running the React PWA App for HIS (Hospital Information System)

## Introduction

This documentation will guide you through the steps to run the React PWA app for a Hospital Information System (HIS). The app uses ReactJS for the front end and Django REST framework for the backend.

## Prerequisites

Before you get started, ensure that you have the following prerequisites installed:

* Node.js and npm (Node Package Manager)
* Python3 and pip
* Git
* Django and Django rest framework
* PostgreSQL (or your preferred database) -> This project is using PostgreSQL
* A code editor (e.g., Visual Studio Code, Atom, sublime Text)
* Virtual environment installed and activated in your code editor

## React Js Installation

1. ### Clone Repository

Open your computer Terminal(Command Line) and type this code  

![Screenshot from 2023-11-06 14-41-49](https://github.com/RonG305/PWA-student-app/assets/106582548/be22950f-48e2-4015-b545-620e663187fa)

2. ### navigate to affamHIS directory , then frontend and then type npm install to install all the dependencies required for Reactjs to work

![Screenshot from 2023-11-06 14-43-24](https://github.com/RonG305/PWA-student-app/assets/106582548/3b4f8652-87d0-44e7-831d-1415a0bb5f3c)

* These are the dependencies for the reactjs 

```{
  "name": "frontend",
  "version": "0.1.0",
  "private": true,
  "dependencies": {
    "@testing-library/jest-dom": "^5.17.0",
    "@testing-library/react": "^13.4.0",
    "@testing-library/user-event": "^13.5.0",
    "bootstrap": "^5.3.2",
    "mdb-react-ui-kit": "^6.3.0",
    "react": "^18.2.0",
    "react-bootstrap": "^2.9.1",
    "react-dom": "^18.2.0",
    "react-icons": "^4.11.0",
    "react-router-dom": "^6.18.0",
    "react-scripts": "5.0.1",
    "web-vitals": "^2.1.4",
    "workbox-background-sync": "^6.6.0",
    "workbox-broadcast-update": "^6.6.0",
    "workbox-cacheable-response": "^6.6.0",
    "workbox-core": "^6.6.0",
    "workbox-expiration": "^6.6.0",
    "workbox-google-analytics": "^6.6.0",
    "workbox-navigation-preload": "^6.6.0",
    "workbox-precaching": "^6.6.0",
    "workbox-range-requests": "^6.6.0",
    "workbox-routing": "^6.6.0",
    "workbox-strategies": "^6.6.0",
    "workbox-streams": "^6.6.0"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  "eslintConfig": {
    "extends": [
      "react-app",
      "react-app/jest"
    ]
  },
  "browserslist": {
    "production": [
      ">0.2%",
      "not dead",
      "not op_mini all"
    ],
    "development": [
      "last 1 chrome version",
      "last 1 firefox version",
      "last 1 safari version"
    ]
  }
} 
```


3. ### Now type on the terminal ```( npm run dev ) to run react server
![Screenshot from 2023-11-06 14-51-15](https://github.com/RonG305/PWA-student-app/assets/106582548/4f13e630-2e6c-466e-8ec2-adb117023650)


## Django and Djangorest framework Installation

1. ### Open another terminal and go to Backend directory
![Screenshot from 2023-11-06 15-07-16](https://github.com/RonG305/PWA-student-app/assets/106582548/2a2206d7-651c-473b-884c-325a23d20b0f)

2. ###  install virtual environment and activate
For Linux and Mac users

![Screenshot from 2023-11-06 15-12-20](https://github.com/RonG305/PWA-student-app/assets/106582548/9849d39b-3581-42ca-9257-5c20b10380dd)

For windows users
////

3. ### install Django, djangorestframework , psycopg2-binary and python cors-headers

![Screenshot from 2023-11-06 15-18-56](https://github.com/RonG305/PWA-student-app/assets/106582548/d7243f9a-6ba3-4fa8-92f2-80b5883408b2)

4. ### Ensure you have configured your PostgresQL database well for the app to work

5. ### migrate to create database tables

![Screenshot from 2023-11-06 15-28-19](https://github.com/RonG305/PWA-student-app/assets/106582548/ad4fcda9-8982-439f-9801-57811f831d61)


6. ### Now type "python manage.py runserver" and ensure it runs on port 8000

![Screenshot from 2023-11-06 15-21-11](https://github.com/RonG305/PWA-student-app/assets/106582548/a64aa2b1-2e6c-45bd-940c-9210ff789bba)

7. ### Now your app will be well to function as expected 

 
## Conclusion
You have successfully set up and run the React PWA app for the Hospital Information System. For further details or customization, refer to the codebase and documentation provided in the project repository.





    

