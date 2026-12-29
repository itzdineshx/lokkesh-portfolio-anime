<div align="center">
  <img src="public/icon.png" alt="Lokkesh portfolio icon" width="88" />
  <h1>Lokkesh.exe — Anime Portfolio</h1>
  <p>An anime-inspired portfolio for Lokkesh U P, an AI & Data Science student in Chennai.</p>
  <p>
    <img alt="React" src="https://img.shields.io/badge/React-18-149ECA?logo=react&logoColor=white" />
    <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" />
    <img alt="Vite" src="https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white" />
    <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white" />
    <img alt="Supabase" src="https://img.shields.io/badge/Supabase-contact_form-3FCF8E?logo=supabase&logoColor=white" />
    <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-yellow.svg" /></a>
  </p>
</div>

## Overview

This single-page portfolio presents an origin story, education, project cards, resume, social links, an anime carousel, and a contact form. The interface uses manga-inspired panels, animated accents, responsive navigation, a light/dark toggle, and optional background audio.

<div align="center">
  <img src="src/assets/lokkesh-avatar.jpg" alt="Lokkesh avatar used in the portfolio hero section" width="200" />
  <br />
  <sub>The hero avatar is loaded from this repository. The site icon above is also stored here; neither image is an invented screenshot.</sub>
</div>

## Explore the site

| Section | What it shows |
| --- | --- |
| **Hero** | Intro, avatar, animated background, and entry button |
| **Origin Story** | Background and animated skill bars |
| **Training Arc** | Education timeline |
| **Missions** | Six project cards with descriptions and technology tags |
| **Character Profile** | Resume preview and PDF link |
| **Connect** | Social platform cards |
| **Anime Journey** | Auto-advancing carousel with manual controls |
| **Summon Me** | Contact form that submits to Supabase |

## Architecture

~~~mermaid
flowchart TD
    Browser["Browser"] --> App["React app / routing"]
    App --> Index["Index page"]
    Index --> Sections["Portfolio sections"]
    Sections --> Assets["Local avatar, icon, resume, audio"]
    Sections --> Contact["Contact form"]
    Contact --> Client["Supabase client"]
    Client --> Messages["messages table"]
~~~

The entry point is <code>src/main.tsx</code>. <code>src/App.tsx</code> provides routing and UI providers; <code>src/pages/Index.tsx</code> assembles the sections. Styling lives in <code>src/index.css</code>, <code>src/App.css</code>, and <code>tailwind.config.ts</code>. The contact form imports <code>src/lib/supabase.ts</code>, which reads the <code>VITE_SUPABASE_URL</code> and <code>VITE_SUPABASE_ANON_KEY</code> environment variables. An additional generated client exists under <code>src/integrations/supabase/</code>, but the contact form does not import it.

## Visitor workflow

~~~mermaid
flowchart LR
    Arrive["Open portfolio"] --> Browse["Browse sections"]
    Browse --> Explore["Explore projects and resume"]
    Browse --> Connect["Open social links"]
    Browse --> Form["Send a message"]
    Form --> Insert["Insert into Supabase messages"]
    Insert --> Feedback["Show success or error toast"]
~~~

The navigation scrolls to sections on the same page. The resume button opens <code>public/lokkesh_resume.pdf</code> in a new tab. The music button plays or pauses <code>public/naruto_theme.mp3</code> after a visitor chooses to enable it.

## Run locally

**Prerequisites:** Node.js and npm. The repository also includes a Bun lockfile if you prefer Bun.

~~~bash
git clone https://github.com/itzdineshx/lokkesh-portfolio-anime.git
cd lokkesh-portfolio-anime
npm ci
npm run dev
~~~

Open the local URL printed by Vite (normally <code>http://localhost:5173</code>). For a production build, run <code>npm run build</code> and then <code>npm run preview</code>; run <code>npm run lint</code> to check the code.

### Configure the contact form

Create a <code>.env.local</code> file at the project root:

~~~dotenv
VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_PUBLIC_ANON_KEY
~~~

The form inserts <code>name</code>, <code>email</code>, and <code>message</code> into a <code>messages</code> table. Create that table in your own Supabase project and configure the required insert permissions and row-level security policy before testing submissions. No schema migration for this table is committed here. Keep service-role keys out of browser environment variables. Without a configured Supabase project, the portfolio UI can still run, but message submission will fail.

## Project structure

~~~text
public/                    Icon, resume PDF, background audio
src/assets/                Hero avatar
src/components/            Portfolio sections and reusable UI
src/hooks/                 Shared hooks
src/lib/supabase.ts        Contact form Supabase client
src/pages/Index.tsx        Single-page section composition
src/App.tsx                Router and UI providers
supabase/                  Local Supabase configuration
~~~

## Content notes

- The project card “Live Demo” and “View Code” buttons currently point to generic <code>github.com</code> URLs. Replace them with the relevant project links before sharing the site publicly.
- The GitHub and LinkedIn social cards currently point to placeholder video URLs. Update those links in <code>src/components/SocialSection.tsx</code>.
- The provided images are the site icon and hero avatar; the repository does not currently include a full-page screenshot.

## License

Released under the [MIT License](LICENSE).
