# AYA wedding planner

A wedding planning website for 16 June 2027: countdown, checklist, budget, guest list with RSVPs, vendors and notes.
Data is saved in Firebase (free) and syncs across phone, computer and anyone you allow.

## One-time Firebase setup (about 10 minutes)

1. Go to https://console.firebase.google.com and click **Create a project**. Name it `aya-wedding`. You can turn Google Analytics off.
2. In the left menu open **Build > Authentication**, click **Get started**, choose **Email/Password**, turn it on and save.
3. On the **Users** tab click **Add user** and create an account with your email and a password. Do the same for your partner if they should edit the plan too.
4. Open **Build > Firestore Database**, click **Create database**, pick a location near you and choose **production mode**.
5. In Firestore open the **Rules** tab, paste everything from `firestore.rules`, replace `YOUR_EMAIL_HERE` with your email (add more emails in quotes separated by commas), and click **Publish**.
6. Click the gear icon > **Project settings**. Under **Your apps** click the web icon `</>`, name it `AYA`, and register it (no hosting). Copy the `firebaseConfig` values into `config.js`.
7. In **Authentication > Settings > Authorized domains**, add the site's address, for example `bashirzrik.github.io`.

## Add to your phone's home screen

Open the site in Safari (iPhone) or Chrome (Android), tap **Share > Add to Home Screen** (iPhone) or **⋮ > Add to Home screen** (Android). The AYA icon appears on your home screen.
