# Mīnus 5

A 10-week home workout app (Latvian UI). Static files only, so it runs on GitHub Pages and installs on iPhone/iPad from Safari via Share → Add to Home Screen.

## Publish on GitHub Pages

1. On github.com create a new repository, e.g. `minus5`. It must be **Public** for free GitHub Pages.
2. In the empty repo click **uploading an existing file**, drag in everything from this folder (including the `img` folder), and commit.
3. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then Save.
4. After about a minute the site is live at `https://<your-username>.github.io/minus5/`.

## Install on iPhone / iPad

Open the link in **Safari** → **Share** → **Add to Home Screen**. It gets the −5 icon, opens full screen and works offline after the first visit.

## Guided workout

Open a day → **Sākt ar iesildīšanos** or **Sākt bez iesildīšanās** (skip the warm-up if already warmed up elsewhere). The app walks through warm-up, every set, rests and cool-down with timers and sound cues. Timed steps advance by themselves; rep-based sets advance on **Pieeja pabeigta**. Closing mid-way saves the position for the same day. Finishing marks the day as done.

## Notes

- Progress (ticked workouts, weight, measurements) is stored on the device only. Use the app from the home-screen icon; it keeps its own storage there.
- Back up regularly: Progress tab → **Rezerves kopija → Saglabāt kopiju** saves a `.json` file (on iPhone/iPad the share sheet opens, so you can save it to Files/iCloud or send it). **Atjaunot no faila** restores it on the same or another device.
- To update the app later, replace the files in the repo and raise `VERSION` in `sw.js` (e.g. `minus5-v2`) so devices pick up the new files.
