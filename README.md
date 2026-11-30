# Round Scorer — installable app

Everything here is static files. Host the folder anywhere with HTTPS (GitHub Pages is free), then open the link on your phone and add it to your home screen.

## Put it online with GitHub Pages
1. On github.com create a new repository (e.g. `round-scorer`), public.
2. Upload every file in this folder, keeping the `icons` folder (Add file > Upload files).
3. Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)` > Save.
4. After a minute your app is at `https://<your-username>.github.io/round-scorer/`.

## Install on your phone
- iPhone (Safari): open the link > Share > Add to Home Screen.
- Android (Chrome): open the link > menu > Install app (or Add to Home screen).

It then opens full screen with its own icon and works with no signal. Rounds are saved on that phone.

## Updating
Replace `index.html`, then change `VERSION` in `sw.js` (e.g. `round-scorer-v2`) so phones pick up the new copy.

## Live sharing (rounds and tournaments)
This copy already knows your database (`round-scorer-default-rtdb`) and finds its address automatically, so nobody needs to paste anything. The one thing you must do is publish the rules in step 3 below, otherwise sharing will not work. (If you ever move to a different database, edit `DEFAULT_BACKENDS` in `index.html`.)

Inside Claude, sharing works automatically. In the installed app it needs a free Firebase Realtime Database, set up once:

1. Go to console.firebase.google.com, sign in with a Google account and choose **Create a project** (any name, you can turn Google Analytics off).
2. In the project, open **Build > Realtime Database > Create Database**. Pick a location near you and start in **locked mode**.
3. Open the **Rules** tab, replace everything with the text below, and press **Publish**:

```
{
  "rules": {
    "rounds":      { "$code": { ".read": true, ".write": true } },
    "tournaments": { "$code": { ".read": true, ".write": true } },
    "courses": { "$code": { ".read": true, ".write": true } }
  }
}
```

4. Back on the **Data** tab, copy the address at the top. It looks like `https://your-project-default-rtdb.firebaseio.com`.
5. In the app, open Setup > Live round (or Tournaments > Join a live tournament), paste the address and press Save. Do this once on each phone, or send the address to whoever maintains the app and have it built in so nobody needs to paste it.

How it works: someone presses Start a live round (or Start sharing on a tournament) and gets a 6-character code. Everyone else enters that code and sees every score as it is entered. Anyone with the code can enter scores. The rules above let people read and write only by knowing a code; nobody can list the rounds in your database, so keep the codes among your group.

To build the address in for everyone, put it between the quotes in `var DEFAULT_BACKEND = '';` inside `index.html` and bump `VERSION` in `sw.js`.

## Handicaps

Players can be entered with a Handicap Index. The app converts it to a course handicap using the course rating and slope (index x slope / 113 + (rating - par)), then applies the allowance percentage you choose. The four Stowmarket tees have their ratings built in; for other courses add the rating and slope in the course editor. Typing a handicap directly turns the calculation off for that player.

## Shared courses

A course can be shared by code from the course editor, and people it is shared with can send suggested stroke index fixes. This needs the `courses` entry in the Firebase rules above (add it, then press Publish in the Rules tab).
