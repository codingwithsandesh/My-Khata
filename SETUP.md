# Put your khata online (about 20 minutes, on a computer)
1. At console.firebase.google.com create a project, then add a Web app.
2. Copy its config into `index.html`: `const CONFIG={ apiKey:"…", authDomain:"…", projectId:"…", appId:"…" };`
3. Authentication > Sign-in method: enable Google. For phone login also enable Phone, which needs the paid Blaze plan (SMS is billed). Set the SMS region policy to your country.
4. Create a Firestore database (production mode).
5. Install Node.js, then in this folder run:
   npm install -g firebase-tools
   firebase login
   firebase use --add
   firebase deploy
6. Open the Hosting URL on your phone and choose "Add to Home screen".

## Moving your existing records
In the old app: Settings > Backup > Copy. In the new app, after signing in: Settings > Restore.
Receipt attachments do not move, and this version has no attachment upload.

## Important
Google and phone logins start as separate accounts. Sign in with one, then use Settings > Link Google / phone, so both open the same records.
To get records back after reinstalling, open the same URL and sign in the same way.
