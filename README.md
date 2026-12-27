# Order Tracker

A lightweight order tracking website built with plain HTML, CSS and JavaScript.

## Deploy on Vercel
1. Upload this folder to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import that repository.
3. Keep the framework preset as **Other**. No build command or output directory is needed.
4. Deploy.

You can also deploy the folder using Vercel's CLI:
```bash
npx vercel
```

## Data storage
Orders are stored in the browser's `localStorage`. This means:
- Data remains on the same browser/device after refresh.
- It is not synced between devices or users.
- Clearing browser data can remove saved orders.
- The login field is plain text; don't store passwords or sensitive credentials here.
