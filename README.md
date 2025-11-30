works with firebase

added/replaced:
- src/pages/LoginPage.jsx
- src/pages/SignupPage.jsx

updated app.jsx
- Added routes for /login and /signup

ud'd firebase logic
- Inside SignupPage.jsx and LoginPage.jsx, you added:
  - createUserWithEmailAndPassword
  - updateProfile
  - Firestore setDoc for user profiles
  - signInWithEmailAndPassword
  - “Remember me” persistence settings
