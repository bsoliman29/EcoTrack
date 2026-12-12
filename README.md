# EcoTrack – Smart Waste Management and Recycling
Academic project using React, Next.js, Firebase Firestore, and Vercel.

## Setup on Windows / VS Code
1. Install Node.js LTS (22 recommended), Git, and VS Code.
2. Extract the ZIP, open the EcoTrack folder in VS Code, and open Terminal > New Terminal.
3. Run `npm install`.
4. Go to https://console.firebase.google.com/ and create a project (e.g. ecotrack).
5. Project overview > Add app > Web (</>) > Register app. Copy the Firebase web config.
6. Copy `.env.example` to `.env.local` (PowerShell: `Copy-Item .env.example .env.local`). Enter the six values from Firebase config without quotes. Never use a service account private key here. Firebase web config is public; security is enforced by Authentication and Firestore rules.
7. Build > Authentication > Get started > Sign-in method > Anonymous > Enable > Save.
8. Build > Firestore Database > Create database, select Standard edition if offered, choose a region, use production mode. Open Rules, replace the default rules with contents of `firestore.rules`, and Publish. These rules isolate records by anonymous user ID. Records persist in the same browser profile; clearing site data or switching devices may make previous records inaccessible. No cross-device account recovery is provided.
9. Run `npm run dev` and open http://localhost:3000.
10. Run `npm run build` to check production compilation.

## Deploy to Vercel
Create a GitHub repository and push the source (not .env.local or node_modules):
```
git init
git add .
git commit -m "Initial EcoTrack application"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```
Go to https://vercel.com/new, import the repository, select Next.js if not automatically detected, and add the six NEXT_PUBLIC_FIREBASE_* environment variables from .env.local in the project settings. Deploy. If variables are added later, redeploy. Use the generated Vercel URL for submission. If Firebase requires it, add the deployed hostname to Authentication > Settings > Authorized domains. Use your own Firebase and Vercel accounts and monitor free-tier usage.

## Test checklist (run after configuration)
- Open the application; connection status becomes Connected.
- Add Plastic bottles, Plastic, 2 kg, Recycled, today's date. Confirm it appears in table and Firestore under users/{uid}/waste.
- Add Food scraps, Organic, 3 kg, Composted. Total should be 5 kg, recycled 2 kg, diverted 5 kg, recycling rate 40%.
- Edit plastic weight to 4 kg; total should be 7 kg, rate 57%.
- Search for bottles and filter Plastic/Recycled.
- Reject blank descriptions, zero/negative weights and future dates.
- Delete the plastic record; confirm total 3 kg and recycling rate 0%.
- Refresh and verify the remaining record persists.
- Open a private browser window; verify it cannot see the original user's records.
- Resize to mobile width (375px) and verify the form, dashboard and scrollable table.
- Repeat tests on the actual Vercel URL. Do not claim successful deployment before completing them.

## Database structure
`users/{uid}/waste/{recordId}`: name (string), category (string), weight (number, kg), status (string), date (YYYY-MM-DD string). Recycling rate = recycled weight / total weight × 100. Diverted weight = recycled + composted weight. These are user-entered estimates, not independently verified environmental measurements.
