# hire-tom.co.uk

My portfolio site: [hire-tom.co.uk](https://hire-tom.co.uk)

The site runs on TomCMS, a Laravel and Vue CMS I built and install into each site as a Composer package. The CMS itself lives in a separate private repository. This repository is the site that sits on top of it: the theme, the site-specific settings and the deploy script.

## What's in here

- `resources/css/variables.css`: the theme. Brand colours, fonts and the styling for this site's pages, like the home page, the project case studies and the contact page.
- `public/`: favicons, app icons and the image used for link previews
- `deploy.sh`: builds the site and deploys it over SSH
- Everything else is a standard Laravel app that loads the CMS package

## What the CMS provides

Pages, the page builder and widgets, the shop, blog, booking calendars, image handling and the admin area all come from TomCMS. More about it: [hire-tom.co.uk/work/tomcms](https://hire-tom.co.uk/work/tomcms)

You can try the CMS as a guest at [hire-tom.co.uk/cms/login](https://hire-tom.co.uk/cms/login). You can build your own demo page, and the rest of the site stays read-only.

## Stack

Laravel 12, Vue 3, Inertia.js, TypeScript, Vite, MySQL, Cloudinary for images and Sentry for error tracking.
