# Steel Deals

A responsive affiliate product showcase website.

## Run locally
Open `index.html` in a browser, or use VS Code with the Live Server extension.

## Deploy with GitHub Pages
1. Create a new GitHub repository (for example, `steel-deals`).
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. The public URL will appear in the Pages settings.

## Add products
Open the published site and click **Manage**. Add an image, product name, optional category/price/description, and the affiliate URL.

## Important limitation of this starter version
This is a static, front-end-only website. Products added through **Manage** are saved in that browser's local storage only. They do not sync to GitHub or appear automatically for other visitors/devices. The example products use sample links and must be replaced with your real affiliate links.

For a shared admin dashboard where you add products once and every visitor sees them, connect a backend/database and secure admin login (for example, Supabase or Firebase). Do not put private API keys or passwords in this static repository.

## Affiliate disclosure
The footer includes a basic affiliate disclosure. Update it to match the rules of each affiliate program you join.
