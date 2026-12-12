# Abantu Companies & Business Services website

A responsive, static website built with HTML, CSS and vanilla JavaScript. It can be hosted on GitHub Pages.

## Files
- `index.html` — page content and structure
- `styles.css` — layout, colours and responsive styling
- `script.js` — mobile navigation, current year and enquiry email

## Preview locally
Open `index.html` in a browser. For a local development server, use the Live Server extension in Visual Studio Code.

## Publish with GitHub Pages
1. Create a public GitHub repository, for example `abantu-companies-website`.
2. Upload `index.html`, `styles.css`, `script.js` and this README to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. GitHub will provide the published website address after deployment.

## Before launch: confirm these details
- Confirm that the advertised R895 company-registration starting price, inclusions and any third-party fees are accurate.
- Add the official Abantu WhatsApp number and Facebook page URL if these should appear on the site.
- Review the privacy wording and add a complete POPIA privacy notice that reflects the actual information-handling practices.
- Connect a real form service if you want enquiries submitted without the visitor's email application opening. The current form uses `mailto`.
- Use a secure backend/payment provider for checkout, payments and document uploads. Do not collect ID documents or sensitive information through this static site.

## Custom domain
After GitHub Pages is enabled, add `abantucompanies.co.za` in the repository's **Settings → Pages → Custom domain**. Then configure the DNS records at your domain provider exactly as GitHub's instructions specify, and enable HTTPS when available.
