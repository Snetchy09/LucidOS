# LucidOS

LucidOS is a desktop operating system that I have been building. LucidOS contains built in applications, a desktop app launcher, a file system, a login system and a programming language named Lucid script. it lets users create applications that run inside LucidOS. I also plan to support programming languages in future versions of LucidOS.
test it here: https://snetchy09.github.io/LucidOS/
the LucidOS+ payment system is currently in test mode, so do not enter any payment information!. you can contact me at daliyoucefiyad2009@gmail.com if you want me to enable it for you

## Run LucidOS Locally

LucidOS is a Vite project that runs in a regular web browser.

### What you need

- Node.js 22
- npm
- A Supabase project
- The Lucid backend for app publishing and payments

Node.js 22 is the version used by the GitHub Pages build.

### Getting started

Clone the project and install the dependencies:

```bash
git clone https://github.com/Snetchy09/LucidOS.git
cd LucidOS
npm ci
```

Create a `.env` file in the root of the project and add:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
VITE_LUCID_PUBLISH_API_URL=https://your-backend.example.com
```

`VITE_SUPABASE_URL` is your Supabase project URL. `VITE_SUPABASE_PUBLISHABLE_KEY` is the public key used by the browser, not a service-role key. `VITE_LUCID_PUBLISH_API_URL` should point to the Lucid backend.

Start LucidOS:

```bash
npm run dev
```

Vite will print the local address, usually `http://localhost:5173`.

If the Supabase variables are missing, LucidOS can still open, but accounts and Lucid Store features that rely on Supabase will not work.

### Set up Supabase

Create a Supabase project and enable email/password authentication. You will also need to add your local and production website URLs to Supabase's allowed redirect URLs.

The SQL files in `supabase/migrations/` set up the Lucid Store, developer accounts, reviews, submissions, and the reviewer workflow. Apply them from oldest to newest in the Supabase SQL Editor:

```text
20260905_publish_storage.sql
20260907_gate_review_comments_and_refund_status.sql
20260907_lucid_store_completion.sql
20260907_lucid_reviewer_workflow.sql
20260907_store_gallery_and_paint.sql
20260907_fix_store_stats_visibility.sql
```

The frontend currently redirects users back to `https://snetchy09.github.io/LucidOS/` after email sign-up and password recovery, so that URL should be allowed in Supabase authentication settings. If you deploy LucidOS somewhere else, update the redirect URLs in the frontend code too.

### Set up the backend

LucidOS uses a separate backend for publishing apps, uploading packages, reviewer access, and payments:

- https://github.com/Snetchy09/lucid-backend
- https://lucid-backend.vercel.app

The backend needs these environment variables:

```env
B2_REGION=your_backblaze_region
B2_BUCKET_NAME=your_bucket_name
B2_APPLICATION_KEY_ID=your_application_key_id
B2_APPLICATION_KEY=your_application_key
B2_PUBLIC_BASE_URL=https://your-public-bucket-url
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your_supabase_anon_key
LUCID_ORIGIN=https://snetchy09.github.io/LucidOS/
B2_PRO_MAX_APP_BYTES=your_maximum_package_size
```

Keep the Backblaze application key and all server-only Supabase credentials private. The `LUCID_ORIGIN` value must match the website allowed by the backend's CORS settings.

The LucidOS+ payment system is still in test mode. Do not enter real payment information while testing.

### Build for production

Create a production build with:

```bash
npm run build
```

The finished files are placed in `dist/`. To preview that build locally:

```bash
npm run preview
```

### GitHub Pages deployment

The repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`. It builds LucidOS with Node.js 22 and deploys `dist/` to GitHub Pages.

Before deploying, enable GitHub Pages for the repository and choose **GitHub Actions** as the Pages source. Add these variables in **Repository settings → Secrets and variables → Actions → Variables**:

```text
VITE_SUPABASE_URL
VITE_SUPABASE_PUBLISHABLE_KEY
VITE_LUCID_PUBLISH_API_URL
```

Pushing to `master` automatically runs the deployment workflow.

## Features

LucidOS has built‑in apps:
  terminal: a terminal with commands for creating and editing files
  
  calculator : a simple calculator for basic math

  browser : a web browser , Many websites block displaing in an iframe so only Wikipedia works

  notes: a simple notes app where you can save recipies, ideas or important information

  text editor : edit and save text files

  files : access your LucidOS files, including drawings, music and installed apps

  calendar: save events and special days

  Lucid paint: a drawing app with both pixel and smooth drawing modes, as well as an animation mode

  Lucid media: a music app where you can play music and create cool beats!

  Lucid store: browse apps install them and rate them. community made apps will come as soon as LucidOS have users

  Lucid studio: create simple games and applications using Lucid script, you can keep your apps for yourself or Publish them for a chance to have them appear in the Lucid store! more programming language support is planned

  settings: change to a custom wallpaper, switch between light and dark mode,  manage your account and subscription information and check your app submissions status, and uninstall apps or erase your storage.

LucidOS also has some features that make it different from a normal OS since the orb acts as the start menu and desktop icons can be dragged around freely without a grid and users can create their own applications inside LucidOS

## LucidOS+ pro features

LucidOS+ is currently in test mode
Planned and tested LucidOS+ features include:
  1 GB of storage for Lucid Store apps
  Custom published app icon instead of simple emojis
  The ability to comment on apps on Lucid store
  and even bieng ableto review other users submitted apps and accept or reject them

## Used Providers

  Supabase : auth and store database

  Backblaze: storing published Lucid store apps (warehouse)

  Vercel: publish API

  Lemon Squeezy: payment system

  Resend: custom cool emails

## How I Built It

I built LucidOS as a way to experiment with making a desktop completely inside a browser , I worked on the desktop, launcher, file system, applications, Lucid script, Lucid studio, authentication, app publishing and the services used by the store, A lot of the work was also testing the project finding bugs changing things that did not work well and trying ideas for how LucidOS should feel
I used AI tools during development, for debugging and writing the code , but eventually i rewrote most of the AI work ,cleaned its leftover and understood what was going on

## Future Plans

Some things I want to add in development:
  java script, html and css support in Lucid Studio

  A real working LucidOS+ payment system

  importing projects from a computer into Lucid studio

  possibly turning LucidOS into an operating system one day

## Why I Built It

I have always wanted to make an operating system that looks different from the other operating systems i saw, I also liked the idea of having a place where users could make their own cool apps and share them with other people through the Lucid store, that idea is a part of why i started LucidOS, i wanted it to become more than UI and eventually become its own small community where people can use LucidOS create things, inside it and share them with others
