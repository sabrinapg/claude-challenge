# Fridgy: run it on a MacBook

Fridgy is one file, `Fridgy.html`. No install, no account, no build step.

## Quickest: just open it

1. Download `Fridgy.html`.
2. Double-click it. It opens in Safari or Chrome.

That's it. On a laptop it shows inside an iPhone frame.

## Better: run it on localhost (2 minutes)

Use this if you want the app to save your data reliably, or want to try it on your phone.

1. Put `Fridgy.html` in a folder, e.g. `Downloads`.
2. Open **Terminal** (press `Cmd + Space`, type `Terminal`, press Enter).
3. Go to the folder and start a small web server. Python comes with macOS:

   ```bash
   cd ~/Downloads
   python3 -m http.server 8000
   ```

   If macOS asks to install developer tools, click **Install** and run the command again.

4. Open **http://localhost:8000/Fridgy.html** in your browser.
5. To stop the server, go back to Terminal and press `Ctrl + C`.

### See it on your iPhone

1. Keep the server running, with the Mac and iPhone on the same Wi-Fi.
2. Find your Mac's IP: **System Settings → Wi-Fi → Details**, e.g. `192.168.1.23`.
3. On the iPhone, open Safari and go to `http://192.168.1.23:8000/Fridgy.html`.
4. Optional: **Share → Add to Home Screen** to open it like an app.

## Using VS Code instead

1. **File → Open Folder…** and pick the folder with `Fridgy.html`.
2. Install the **Live Server** extension.
3. Right-click `Fridgy.html` → **Open with Live Server**. It reloads every time you save.

## What works where

| Feature | Opened locally | Opened in Claude |
|---|---|---|
| Setup, calorie goal, fridge, tonight's picks | ✅ | ✅ |
| Recipes, swaps, step-by-step cooking, € saved | ✅ | ✅ |
| Spending tracker and bank CSV import | ✅ | ✅ |
| Deals (sample data) and store map links | ✅ | ✅ |
| 📸 Photo scan of your fridge | ❌ | ✅ |
| 💬 Ask Fridgy chat | ❌ | ✅ |

The photo scan and chat use Claude, so they only appear when the app is opened in Claude. Elsewhere they hide themselves and everything else keeps working.

## Good to know

- **Your data stays in your browser.** Nothing is uploaded. Each browser and address keeps its own copy.
- **Start fresh:** in the browser, open the developer console (`Cmd + Option + J` in Chrome) and run `localStorage.removeItem("fridgy-v2")`, then reload.
- **Deals are sample data.** Prices and restaurant comparisons are rough estimates.
- **Port 8000 busy?** Use another number, e.g. `python3 -m http.server 8080`, and change the address to match.
