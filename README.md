# Mimiko Camera Rental System

Responsive camera-rental prototype built with HTML, CSS, vanilla JavaScript and LocalStorage.

## Run locally
- Extract the ZIP.
- Open `index.html` in a browser, or open the folder in VS Code and use Live Server.

## Demo accounts
- Customer: `customer@mimiko.com` / `customer123`
- Admin: `admin@mimiko.com` / `admin123`

## Publish on GitHub Pages
1. Create a GitHub repository (for example `mimiko-camera-rental`).
2. Upload all files and folders from this project to the repository root.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main`, folder `/ (root)`, then Save.
6. Wait for the published URL shown in the Pages section.

## Prototype limitations
- LocalStorage data is stored in the current browser only; it is not a shared online database.
- Login and role checks are demo-only and are not secure production authentication.
- Payments are simulated; no real payment gateway is connected. Do not enter real payment details.
- Uploaded receipt images are represented by a filename/reference in this prototype.
- Clear this site's LocalStorage to reset demo data.
