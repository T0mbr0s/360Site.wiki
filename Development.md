## Overview
Use the Firebase CLI to locally host the site and test your branch. When ready, create a pull request to main. Once the pull request is complete, GitHub actions will activate and automatically deploy the site.  
  
## Firebase CLI
[Install Firebase CLI](https://firebase.google.com/docs/cli)  
- Run `firebase login` to login to Firebase.  
- Run `firebase projects:list` to ensure the CLI is setup correctly.  
  
## Host Website Locally
Within the directory of the project, run `firebase emulators:start` to host the site on localhost:5000  
- Disable caching at the top of the network tab in the chrome developer tools window (F12)