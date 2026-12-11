# GSTHD Layouts

Layouts for [GSTHD](https://github.com/tensai-qc/GSTHD) (Gossip Stones Tracker HD), the item and hint tracker for the Ocarina of Time Randomizer.

## Adding or updating a layout

Anyone with a GitHub account can propose a layout, from the browser, without installing anything:

1. Test the layout in GSTHD first (Load Layout → Import…).
2. Open the [Layouts folder on GitHub](https://github.com/tensai-qc/GSTHD-Layouts/tree/main/Layouts), then **Add file → Upload files**.
3. Drag in a folder named after you, with your layout inside (for example `YourName/S10.json`). To update one of your layouts, open your folder instead and drop the new version, with the same file name.
4. Describe the layout in a few words, then click **Propose changes** and **Create pull request**.

GitHub makes your own copy of the repository along the way (a fork).

If your layout has its own sometimes hints list, upload it to `Hints` the same way and say which layout it goes with.

If your layout uses templates (`"Template": "Templates/YourName/items.json"`), upload them to `Templates/YourName` the same way. Download… gets them with the layout.

A layout shows in GSTHD (Load Layout → Download…) once it is on `main` and listed in `index.json`:

```json
{ "path": "Layouts/YourName/S10.json" }
```

A layout that needs a newer version of GSTHD than the one users have says so in its entry, for example `{ "path": "Layouts/YourName/S11.json", "version": 4 }`: older versions show it greyed out instead of downloading it.

GitHub can take a few minutes to serve the new version.

File paths are the same as in a GSTHD folder: a file downloads to the same place in the user's GSTHD folder.
