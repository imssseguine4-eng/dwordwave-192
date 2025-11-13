
# DailyGrid Static Blog

This is a simple, responsive, and SEO-friendly static blog created with pure HTML and CSS. It's designed to be lightweight and easily deployable on various free static hosting services.

## Project Details

*   **Blog Name:** DailyGrid Blog
*   **Language:** English
*   **Theme:** Clean, modern, grid-based layout.
*   **Font:** Inter (Sans-Serif)
*   **Tone of Voice:** Informative & Straightforward

## Features

*   **Fully Responsive:** Uses a mobile-first approach with CSS Grid and Flexbox for optimal viewing on all devices.
*   **SEO Optimized:** Built with semantic HTML, unique meta tags for each page, and a clean structure.
*   **Static Search:** Includes a search bar leading to a comprehensive site index, providing a user-friendly way to find articles on a static site.
*   **Categorized Content:** Articles are organized by supermarket on the "Offers" page for easy navigation, with three articles per category.
*   **No Dependencies:** Pure HTML and CSS. No JavaScript, frameworks, or external libraries are required.
*   **Easy to Customize:** Colors, fonts, and spacing are controlled via CSS variables in `styles.css`.
*   **Scalable Structure:** Easily add new articles by creating new HTML files and adding a link to the corresponding category on `offers.html`.

## File Structure

```
/
├── index.html                       # Main homepage
├── search.html                      # Static search/sitemap page
├── offers.html                      # Main category listing page
├── about.html                       # Sub-page for about information
├── contact.html                     # Sub-page for contact details
├── article-checkers.html
├── article-checkers-budget-meals.html
├── article-checkers-sixty60.html
├── article-shoprite.html
├── article-shoprite-money-market.html
├── article-shoprite-ritebrand.html
├── article-picknpay.html
├── article-picknpay-smartshopper.html
├── article-picknpay-qualisave.html
├── article-woolworths.html
├── article-woolworths-wrewards.html
├── article-woolworths-prepared-meals.html
├── article-spar.html
├── article-spar-brands.html
├── article-spar-store-types.html
├── article-foodlovers.html
├── article-foodlovers-grocery.html
├── article-foodlovers-mailer.html
├── article-boxer.html
├── article-boxer-butchery.html
├── article-boxer-essentials.html
├── article-makro.html
├── article-makro-mrewards.html
├── article-makro-appliances.html
├── article-bluffmeat.html
├── article-bluffmeat-freezer.html
├── article-bluffmeat-specialty.html
└── styles.css                       # Single CSS file for all styling
```

## How to Deploy for Free

This static website can be hosted for free on several platforms. Here’s how to do it with some popular options:

1.  **Netlify:**
    *   Sign up for a free account.
    *   Connect your GitHub, GitLab, or Bitbucket account.
    *   Create a new site from your repository.
    *   Netlify will automatically detect it's a static site and deploy it. No build command is needed.

2.  **Vercel:**
    *   Sign up for a free account.
    *   Connect your Git repository.
    *   Vercel will auto-detect the static files and deploy them.

3.  **GitHub Pages:**
    *   Create a public repository on GitHub named `<your-username>.github.io`.
    *   Push all the files to the `main` branch of this repository.
    *   Your site will be live at `https://<your-username>.github.io`.

4.  **GitLab Pages:**
    *   Create a repository on GitLab.
    *   Push your files.
    *   Add a `.gitlab-ci.yml` file to your repository to configure the deployment. GitLab provides templates for static sites.

5.  **Surge.sh:**
    *   Install the Surge CLI: `npm install --global surge`
    *   Navigate to your project directory in the terminal.
    *   Run the command: `surge`
    *   Follow the prompts to deploy your site to a unique URL.

6.  **Cloudflare Pages:**
    *   Sign up for a free Cloudflare account.
    *   Connect your Git repository.
    *   Select your project and Cloudflare will handle the deployment.