# Alan Navarrete — Portfolio Website
This project is a personal portfolio website built using Astro, a modern web framework that allows for fast and efficient development of websites. The website features a responsive design, a carousel for showcasing projects, and a layout that includes a sidebar, header, and footer. The project utilizes various technologies such as Tailwind CSS for styling, Vite for building, and simple-icons for icons.

##  Features
* Responsive design for optimal viewing on various devices
* Carousel for showcasing projects
* Layout that includes a sidebar, header, and footer
* Utilizes Tailwind CSS for styling
* Built with Vite for fast and efficient development
* Includes simple-icons for icons
* Supports dark mode and language toggling

##  Tech Stack
* Astro: A modern web framework for building websites
* Tailwind CSS: A utility-first CSS framework for styling
* Vite: A fast and efficient build tool
* simple-icons: A library of icons for use in the project
* JavaScript: Used for scripting and dynamic functionality
* CSS: Used for styling and layout
* HTML: Used for structuring and content

##  Installation
To get started with the project, follow these steps:
1. Clone the repository using `git clone`
2. Install the dependencies using `npm install` or `yarn install`
3. Start the development server using `npm run dev` or `yarn dev`
4. Build the project using `npm run build` or `yarn build`

##  Usage
To use the project, simply navigate to the website in your web browser. The website is fully responsive and can be viewed on various devices.

##  Project Structure
```markdown
.
├── astro.config.mjs
├── package.json
├── src
│   ├── components
│   │   ├── Footer.astro
│   │   ├── Header.astro
│   │   ├── Sidebar.astro
│   │   ├── ThemeToggle.astro
│   │   └── LanguageToggle.astro
│   ├── data
│   │   ├── skills.js
│   │   └── softskills.js
│   ├── layouts
│   │   └── layout.astro
│   ├── pages
│   │   ├── about.astro
│   │   ├── index.astro
│   │   └── proyects.astro
│   └── styles
│       ├── about.css
│       ├── Header.css
│       ├── proyect.css
│       └── Sidebar.css
├── public
│   ├── favicon.svg
│   └── videos
│       └── NavVid.mp4
└── README.md
```

##  Screenshots

##  Deployment

The site is a static Astro build (`output: 'static'`) and is ready to deploy to Vercel.
Everything related to the domain is driven by a single environment variable, so going
to production later only requires small changes.

### Vercel (Git integration)
1. Import the repository `https://github.com/SrHAO/profile_hao` in Vercel.
2. Framework preset: **Astro** (auto-detected). Build command: `npm run build`. Output directory: `dist`.
3. Add environment variable `SITE_URL` (see `.env.example`) with the final domain, e.g. `https://alannavarrete.com`.
4. Deploy.

### Custom domain
1. In Vercel → Project → **Settings → Domains**, add your domain (apex and/or `www`).
2. Copy the DNS records Vercel shows and apply them at your registrar.
   Typical values (always confirm in the Vercel dashboard):
   - Apex `A` → `76.76.21.21`
   - `www` `CNAME` → `cname.vercel-dns.com`
3. Wait for DNS propagation; Vercel provisions HTTPS automatically.

### Going to production later (only these steps)
1. Update `SITE_URL` locally in `.env` and in Vercel → Settings → Environment Variables.
2. Add the domain in Vercel and configure DNS as shown.
3. Redeploy. Canonical URLs, `sitemap-index.xml` and `robots.txt` update automatically from `SITE_URL`.

> `SITE_URL` is read in `astro.config.mjs` via Vite `loadEnv`. A placeholder (`https://example.com`) is used until the real domain is available.

##  Contributing
Contributions are welcome and appreciated. To contribute, please fork the repository and submit a pull request with your changes.

##  License
This project is licensed under the MIT License.

##  Contact
For questions or concerns, please contact us at [support@example.com](mailto:support@example.com).

##  Thanks Message
Thank you for using our portfolio website project! This is written by [readme.ai](https://readme-generator-phi.vercel.app/).