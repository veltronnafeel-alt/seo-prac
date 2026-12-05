# BrightSmile Demo Dental (SEO Practice Site)

Static HTML, CSS, and minimal JavaScript website for **BrightSmile Demo Dental**, a fictional dental clinic set in Coimbatore, built purely for SEO learning and GitHub Pages deployment at `https://github.com/NAFEEL0403/seo-prac`.

> **Demo Website Notice:** Every page displays *"Demo website for learning. Not a real clinic."* All addresses and phone numbers are obvious placeholders, no personal data or forms are used, and no `LocalBusiness` or `Review` schema markup is included.

---

## Project Structure

- `index.html` — Home page
- `about.html` — About the demo project
- `services.html` — Overview of the five dental care guides
- `teeth-cleaning.html`, `root-canal-treatment.html`, `braces.html`, `dental-implants.html`, `childrens-dentistry.html` — Individual service guides
- `blog.html` — Blog index page
- `blog/routine-teeth-cleaning-guide.html`, `blog/root-canal-myths-and-facts.html`, `blog/kids-dental-care-and-braces-timing.html` — Three beginner-friendly articles with `Article` + `BreadcrumbList` JSON-LD
- `faq.html` — Frequently Asked Questions (`<details>` / `<summary>` accordions)
- `contact.html` — Placeholder Coimbatore clinic details (no forms)
- `css/styles.css` — Mobile-first white & teal stylesheet
- `js/main.js` — Accessible mobile navigation drawer toggle
- `images/` — Compressed WebP Open Graph image (`og-cover.webp`) and lightweight SVG illustrations
- `sitemap.xml` & `robots.txt` — Configured for `https://nafeel0403.github.io/seo-prac/`

---

## Local Preview

Run a local static server from the project root:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/` in your browser.

---

## Deploying to GitHub Pages

Target repository: `https://github.com/NAFEEL0403/seo-prac`  
Expected live URL: `https://nafeel0403.github.io/seo-prac/`

1. Initialize and push the repository files to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Initial BrightSmile Demo Dental static SEO site"
   git branch -M main
   git remote add origin https://github.com/NAFEEL0403/seo-prac.git
   git push -u origin main
   ```
2. On GitHub, open **`https://github.com/NAFEEL0403/seo-prac`** and go to **Settings** -> **Pages**.
3. Under **Build and deployment**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` and folder `/ (root)`
   - Click **Save**.
4. Wait 1–2 minutes and refresh the **Settings -> Pages** screen to see your live link at `https://nafeel0403.github.io/seo-prac/`.

Because all HTML links, stylesheets, scripts, and images use **relative paths** (without a leading `/`), the site works seamlessly both locally and under the `/seo-prac/` subpath.

---

## Where to Add Verification & Analytics Codes

Every HTML page (`index.html`, the 10 other root `.html` files, and the 3 files in `blog/`) includes this placeholder comment inside `<head>` right above `<link rel="stylesheet" ...>`:

```html
<!-- Optional: Add Google Search Console, GA4, and Microsoft Clarity tags here (see README.md) -->
```

Paste your snippets directly underneath that comment (before `</head>`).

### 1. Google Search Console Verification

1. Open [Google Search Console](https://search.google.com/search-console) and add a **URL prefix** property for:
   ```text
   https://nafeel0403.github.io/seo-prac/
   ```
2. Choose **HTML tag** verification, copy the `<meta>` tag, and paste it inside `<head>` of **`index.html`** right below the comment marker:
   ```html
   <meta name="google-site-verification" content="YOUR_VERIFICATION_TOKEN">
   ```
3. Commit and push `index.html`, wait for GitHub Pages to redeploy, then click **Verify** in Search Console.
4. Once verified, open **Sitemaps** in Search Console and submit:
   ```text
   sitemap.xml
   ```
   (which resolves to `https://nafeel0403.github.io/seo-prac/sitemap.xml`).

### 2. Google Analytics 4 (GA4)

To track page views across all pages, paste the GA4 `gtag.js` snippet inside `<head>` of **all 14 HTML files** (`*.html` and `blog/*.html`) right below the comment marker:

```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

Replace `G-XXXXXXXXXX` with your Measurement ID from Google Analytics (**Admin -> Data Streams -> Web**).

### 3. Microsoft Clarity

To collect heatmaps and session insights during practice, paste the Microsoft Clarity snippet inside `<head>` of **all 14 HTML files** (`*.html` and `blog/*.html`) right below the comment marker (or right after the GA4 snippet):

```html
<script type="text/javascript">
  (function(c,l,a,r,i,t,y){
      c[a]=c[a]||function(){(c[a].q=c[a].q||[]).push(arguments)};
      t=l.createElement(r);t.async=1;t.src="https://www.clarity.ms/tag/"+i;
      y=l.getElementsByTagName(r)[0];y.parentNode.insertBefore(t,y);
  })(window, document, "clarity", "script", "YOUR_PROJECT_ID");
</script>
```

Replace `YOUR_PROJECT_ID` with your Clarity project ID from **Clarity -> Settings -> Setup**.

> **Privacy Note:** Before enabling GA4 or Clarity on a public site, consider regional consent rules and keep the site free of personal data inputs.
