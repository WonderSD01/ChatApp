# Firebase Real-Time Chat App

A secure real-time chat application built with Firebase Authentication and Firestore.

## Setup Steps

1. **Create Firebase Project**
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Create a new project or use existing "iptchatapp"

2. **Enable Authentication**
   - In Firebase Console, go to Authentication > Sign-in method
   - Enable "Email/Password" provider

3. **Enable Firestore**
   - In Firebase Console, go to Firestore Database
   - Create database in production mode

4. **Configure Security Rules**
   - In Firestore, go to Rules tab
   - Replace with the rules from `firestore-rules.txt`

5. **Update Firebase Config**
   - In Firebase Console, go to Project settings > General > Your apps
   - Copy the config object
   - Replace the config in `index.html` and `home.html`

6. **Run the App**
   - Open `index.html` in a web browser (preferably with a local server like Live Server in VS Code)
   - Sign up with email/password
   - Start chatting with other users

## Features

- User registration and authentication
- Real-time messaging between users
- Online/offline status indicators
- Typing indicators
- Secure chat rooms (only members can access)

## File Structure

- `index.html` - Login and signup page
- `home.html` - Main chat interface
- `README.md` - This file
- `data-model.md` - Data model and security rules explanation
