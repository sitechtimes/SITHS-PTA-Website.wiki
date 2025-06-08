Welcome to the PTA-Sanity-Website wiki!

## Tech Stack
* [Nuxt](https://nuxt.com/): Vue.js framework for building web applications with server-side rendering, static site generation, and built-in routing
* [Tailwind CSS](https://tailwindcss.com/): CSS framework for fast and consistent UI development
* [GSAP](https://gsap.com/): animation library for smooth transitions & animations
* [Sanity CMS](https://www.sanity.io/docs): headless content management system (CMS) for structured data and live editing

## Getting Started
### Website
1. Clone the repo
2. `cd pta`
3. `npm i`
4. `npm run dev`
5. The localhost server should now be running on localhost:3000/
### Sanity Studio
1. In a new terminal, `cd pta`
2. `cd studio`
3. `npm i`
4. `npm run dev`
5. The Sanity Studio will always be locally hosted on localhost:3333/ \
*You may need to log into your Sanity account, in which you will create on the Sanity website directly at [https://accounts.sanity.io/signup](https://accounts.sanity.io/signup). To edit on Sanity Studio, you will also need DB access from an administrator (ask someone on the team or Whalen)
6. Create a .env file in the base directory, and add these values:
```
GOOGLE_CALENDAR_ID=
GOOGLE_CLIENT_EMAIL=
GOOGLE_PRIVATE_KEY=
```
Ask someone for the specific values since these are meant to be hidden

## Content Management with Sanity
* Use the Sanity Studio to add or update content
* Content types are defined in studio/schemas/. Make and edit all Sanity fields here
* Content updates are supported via GROQ queries, though some waiting time may be required (upwards of 30-60 seconds)

## Development Tips
* Run frontend and Sanity studio in separate terminals, and open a third terminal if you want to test packages
* Use Tailwind’s responsive utilities (sm:, md:, lg:) to create mobile friendly designs
* Organize GSAP timelines for more complex sequences
* **WHEN DEBUGGING CALENDAR WEBHOOK STUFF USE THIS: ```https://api.sanity.io/v2021-10-04/hooks/projects/o006ti7s/wPfqnkiRRPo4FB14/attempts```***

