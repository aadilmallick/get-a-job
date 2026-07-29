# Project Summaries

A comprehensive overview of all projects in the portfolio, including motivation,
tech stack, and results.

---

## Text Fragment URL

**Demo:** https://text-fragment-url-tool.netlify.app/ **Repository:**
https://github.com/aadilmallick/text-fragment-url-tool

### Motivation

Traditional bookmarking only saves the URL, losing the specific position or
context you were reading. The Text Fragment API allows creating URLs that
automatically scroll to and highlight specific text on a page. This tool was
built to make that powerful capability accessible and easy to use.

### Tech Stack

- TypeScript
- HTML/CSS
- Text Fragment API
- Vite (build tool)

### Result

A web app that enables users to generate shareable URLs with precise scroll
positions based on highlighted text. Users can share links that automatically
navigate to specific content on a page, improving information sharing and
reference accuracy.

---

## Latex 2 Unicode

**Demo:** https://latex2unicode.netlify.app/ **Repository:**
https://github.com/aadilmallick/latex2unicode

### Motivation

When writing mathematical equations in plain text (Discord, Slack, emails),
users often need to convert LaTeX symbols to Unicode characters. Existing
solutions were clunky or limited. This project aimed to create a better, more
user-friendly conversion tool.

### Tech Stack

- JavaScript
- HTML
- React + Vite
- LaTeX parsing

### Result

A one-shot AI-generated web app that converts LaTeX mathematical notation to
Unicode characters for easy copy-paste. Provides a cleaner, more intuitive
interface than existing alternatives.

---

## Keep Awake

**Demo:** https://keepawake.netlify.app/ **Repository:**
https://github.com/aadilmallick/wakelock-site

### Motivation

Users often need to keep their screens from sleeping during presentations,
reading, or long tasks. Browser tabs typically can't prevent sleep mode. The
Wake Lock API provides this capability but needs a user-friendly interface.

### Tech Stack

- TypeScript
- HTML/CSS
- Wake Lock API
- Picture-in-Picture (PiP) mode

### Result

A web application that leverages the Wake Lock API to prevent screen sleep
indefinitely or for specified durations. Includes PiP mode for keeping the
screen active even when switching tabs.

---

## Offline File Store

**Demo:** https://offlinefilestore.netlify.app/ **Repository:**
https://github.com/aadilmallick/offline-file-store

### Motivation

Users need reliable offline file storage in the browser for PWAs and
offline-first applications. The Origin Private File System (OPFS) API provides
powerful local storage, but lacks accessible tooling for end users.

### Tech Stack

- TypeScript
- JavaScript
- OPFS (Origin Private File System) API
- Progressive Web App (PWA)
- HTML/CSS

### Result

A Progressive Web App that demonstrates OPFS capabilities, allowing users to
store and manage files offline directly in the browser with persistent storage
that survives page reloads.

---

## Learn French Site

**Demo:** https://learncompletefrench.netlify.app/ **Repository:**
https://github.com/aadilmallick/french-exercise-site

### Motivation

As a French learner, finding comprehensive, structured grammar resources from A1
to B2 with interactive exercises was difficult. Most resources were either
incomplete or lacked practical exercises.

### Tech Stack

- Docusaurus
- Markdown/MDX
- HTML/CSS/JavaScript

### Result

A complete French grammar guide covering A1 through B2 levels with integrated
exercises powered with local storage and clear explanations. Provides learners
with a structured path through French grammar concepts.

---

## Global Scripts Manager

**Demo:** https://github.com/aadilmallick/global-scripts-manager **Repository:**
https://github.com/aadilmallick/global-scripts-manager

### Motivation

Developers often create utility scripts but struggle to manage them globally
across projects. Manually adding scripts to PATH is tedious and error-prone. A
centralized management tool was needed.

### Tech Stack

- TypeScript
- Node.js CLI
- Docker
- Shell scripting
- PATH management

### Result

A CLI tool and server for creating, managing, and adding custom scripts to PATH.
Provides a centralized solution for script management with simple commands for
adding, removing, and listing global scripts.

---

## Assorted VanillaJS

**Demo:** https://assortedvanillajs.netlify.app/ **Repository:**
https://github.com/aadilmallick/assorted-vanillajs

### Motivation

Developers frequently need common JavaScript utilities and patterns but spend
time reimplementing them. A centralized repository of vanilla TypeScript recipes
would save time and provide best-practice examples.

### Tech Stack

- TypeScript
- HTML/CSS
- MDX (for documentation)
- Vite/static site generator

### Result

A comprehensive website containing recipes, utilities, and patterns for vanilla
TypeScript development. Covers topics like image resizing, audio recording, DOM
manipulation, and other common frontend tasks.

---

## Chrome Extension for Saving Websites

**Demo:**
https://chromewebstore.google.com/detail/favsites-storage/milflkgnpcbgnbhgcdkgocfikiclcoce
**Repository:** https://github.com/aadilmallick/store-favorite-websites

### Motivation

Browser bookmarks become cluttered and disorganized. Users needed a dedicated
tool for quick access to frequently visited sites with a clean interface.

### Tech Stack

- TypeScript
- Chrome Extension APIs (Manifest V3)
- HTML/CSS
- Local storage

### Result

A Chrome extension that provides a popup interface for saving and accessing
favorite websites. Offers quicker access than traditional bookmarks with a
streamlined UX.

---

## Youtube Download Trimmer

**Demo:** https://youtube-download-trimmer.fly.dev/ **Repository:**
https://github.com/aadilmallick/youtube-download-trimmer

### Motivation

Users often want specific segments of YouTube videos but must download entire
videos and trim manually. A web-based solution that combines download and trim
functionality would streamline this workflow.

### Tech Stack

- TypeScript
- Node.js/Express backend
- Docker (containerization)
- FFmpeg (video processing)
- HTML/CSS/JavaScript frontend
- Shell scripting

### Result

A full-stack web application that downloads YouTube videos and provides trimming
functionality. Users can specify time ranges and download only the segments they
need, deployed on Fly.io.

---

## Deep Work Dashboard

**Demo:** https://deepworkdashboard.netlify.app/ **Repository:**
https://github.com/aadilmallick/deep-work-dashboard

### Motivation

Achieving deep work requires eliminating distractions and maintaining focus.
Combining a Pomodoro timer with binaural beats for concentration in one
interface would support focused work sessions.

### Tech Stack

- TypeScript
- JavaScript
- HTML/CSS
- Web Audio API
- Pomodoro timer logic

### Result

A productivity tool combining Pomodoro time tracking with binaural beats audio.
Helps users maintain focus during deep work sessions with integrated timing and
ambient sound features.

---

## Music Practice Dashboard

**Demo:** https://musicpracticedashboard.netlify.app/ **Repository:**
https://github.com/aadilmallick/musician-practice-dashboard

### Motivation

Musicians need multiple tools during practice sessions: metronome, timers, and
reference tools. Switching between separate apps disrupts practice flow. An
integrated dashboard would keep everything in one place.

### Tech Stack

- TypeScript
- JavaScript
- HTML/CSS
- Web Audio API (metronome)
- Picture-in-Picture API

### Result

A comprehensive practice dashboard for musicians featuring an integrated
metronome, practice timers, and Picture-in-Picture functionality. Keeps all
essential practice tools accessible in one interface.

---

## Picture in Picture Audio Player

**Demo:** https://pipaudio.netlify.app/ **Repository:**
https://github.com/aadilmallick/pip-audio

### Motivation

Audio players typically require keeping a tab open. The Picture-in-Picture API
could provide persistent audio controls while browsing other sites, but needed
implementation for audio-only content.

### Tech Stack

- TypeScript
- JavaScript
- HTML/CSS
- Picture-in-Picture API
- Web Audio API

### Result

An audio player that uses Picture-in-Picture mode to stay accessible while
browsing other tabs. Supports loading audio from URLs or local files with
persistent playback controls.

---

## Upload Image from Clipboard

**Demo:** https://clipboard-image-to-url.netlify.app/ **Repository:**
https://github.com/aadilmallick/image-clipboard-to-url

### Motivation

Sharing screenshots often requires saving files locally then uploading. A direct
clipboard-to-URL tool would eliminate the intermediate save step and provide
instant shareable links.

### Tech Stack

- TypeScript
- JavaScript
- HTML/CSS
- Clipboard API
- Image hosting service integration

### Result

A web tool that uploads images directly from the clipboard and returns permanent
shareable URLs. Streamlines screenshot sharing workflow by eliminating manual
save and upload steps.

---

## Ultimate Web Block Chrome Extension

**Demo:**
https://chromewebstore.google.com/detail/ultimate-web-blocker/aemknmcplkfnjpanaiclegbapbejendc
**Repository:** https://github.com/aadilmallick/ultimate-web-blocker

### Motivation

Existing website blockers lack advanced features like focus groups and incognito
mode blocking. A more comprehensive blocker would help users maintain
productivity and avoid distractions more effectively.

### Tech Stack

- TypeScript
- JavaScript
- Chrome Extension APIs (Manifest V3)
- HTML/CSS
- SCSS

### Result

A Chrome extension with advanced website blocking features including focus
groups, incognito mode blocking, and customizable block lists. Provides more
control over browsing habits than standard blockers.

---

## Youtube Bookmarker

**Demo:**
https://chromewebstore.google.com/detail/youtube-bookmarker/afkamhoafddblohdfjldodabchpgfofg
**Repository:** https://github.com/aadilmallick/youtube-bookmarker

### Motivation

YouTube's built-in features don't allow saving specific timestamps with personal
notes. For educational content and long videos, being able to bookmark and
annotate specific moments is valuable.

### Tech Stack

- TypeScript
- JavaScript
- Chrome Extension APIs
- HTML/CSS
- Local storage

### Result

A Chrome extension for bookmarking YouTube timestamps with personal notes.
Enhances the video learning experience by allowing users to create searchable,
annotated timestamp collections.

---

## Link Shortener

**Demo:** https://link-shortener-1.deno.dev/ **Repository:**
https://github.com/aadilmallick/link-shortener

### Motivation

Creating a bit.ly clone would provide hands-on experience with Deno, modern
authentication patterns, and key-value storage while building a practical tool
for URL shortening.

### Tech Stack

- TypeScript
- Deno runtime
- React 19 (SSR)
- Deno KV (database)
- OAuth (Google/GitHub)
- CSS

### Result

A full-featured URL shortener built with Deno, featuring Google and GitHub OAuth
login, CRUD operations for short links, and Deno KV for data persistence.
Demonstrates modern Deno development practices.

---

## Three JS Notes

**Demo:** https://threejsnotes.netlify.app/ **Repository:**
https://github.com/aadilmallick/my-notes-docusaurus

### Motivation

While learning various technologies (JavaScript, Git, Bash, Three.js),
organizing and maintaining personal notes became essential. A searchable,
well-organized knowledge base would serve as a long-term reference.

### Tech Stack

- Docusaurus (static site generator)
- Markdown
- React
- CSS

### Result

A comprehensive personal knowledge base with organized notes on JavaScript, Git,
Bash, Three.js, and more. Provides searchable documentation and reference
material for quick lookup.

---

## VibeResume

**Demo:** https://viberesume-ai.vercel.app **Repository:**
https://github.com/aadilmallick/viberesume

### Motivation

Building portfolio websites requires technical expertise, domain purchases, and
hosting fees. Platforms like Wix and Squarespace charge ~$200/year for static
sites with vendor lock-in. Job seekers need an accessible, free solution to
create professional portfolio sites from their resumes without technical
barriers or ongoing costs.

**Market Problem:**

- Technical users face complexity in building and hosting portfolios
- Non-technical users are blocked by lack of web development skills
- Existing platforms (Wix, Squarespace) have high costs and vendor lock-in
- Current solutions limit free users to single sites with branded domains

**VibeResume Solution:**

- Completely free to start (up to 5 sites)
- No vendor lock-in (download generated code)
- Custom domains without watermarks
- Zero learning curve (upload PDF resume)
- AI-assisted editing capabilities

### Tech Stack

- **Frontend:** Next.js, TypeScript, TailwindCSS, ShadCN
- **Authentication:** Clerk (OAuth with GitHub/Google)
- **Payments:** Stripe (via Clerk integration)
- **Database:** PostgreSQL with NeonDB
- **State Management:** Zustand
- **Validation:** Zod
- **AI:** Google Generative AI SDK (Gemini 2.5 Flash)
- **Deployment:** Vercel

**Technical Architecture:**

- Relational database design (users → websites one-to-many)
- Raw SQL queries for CRUD operations
- Clerk for deterministic user IDs and subscription management
- Gemini API for HTML/TailwindCSS generation from PDF resumes
- TailwindCSS CDN + FontAwesome for styling

### Result

Won **Best of Gemini API Usage** at William & Mary hackathon (September 2025).
Created a production-ready SaaS application that generates AI-powered portfolio
websites from resume uploads. Features include:

- Upload PDF resume → Generate portfolio site
- 5 free sites, unlimited with Pro subscription
- Custom slug URLs and sharing
- Download generated code
- AI-assisted editing ("add dark mode")
- Mobile-responsive, sanitized HTML output
- Deployed on Vercel with database on NeonDB

Successfully demonstrated end-to-end full-stack development including
authentication, payments, database design, and AI integration.

---

## Daily Kanban

**Demo:** https://github.com/aadilmallick/daily-kanban **Repository:**
https://github.com/aadilmallick/daily-kanban

### Motivation

Traditional kanban boards carry over tasks indefinitely, leading to overwhelming
backlogs. Combining daily-reset kanban with the Eisenhower Matrix would
encourage focused daily planning and task prioritization.

### Tech Stack

- JavaScript
- HTML/CSS
- React + Vite
- Local storage

### Result

A local-only kanban board that resets daily and integrates the Eisenhower Matrix
for task prioritization. Encourages users to plan each day intentionally and
focus on high-priority tasks.

---

## Portfolio

**Demo:** https://aadilmallick.com **Repository:**
https://github.com/aadilmallick/Portfolio

### Motivation

A personal portfolio website serves as a professional online presence,
showcasing projects, skills, and experience to potential employers and
collaborators.

### Tech Stack

- TypeScript
- SCSS
- CSS
- Custom frontend framework/static site

### Result

A professional portfolio website deployed at aadilmallick.com, showcasing
projects, skills, and contact information with custom styling and responsive
design.

---

## Chrome Summarizer

**Demo:** https://github.com/aadilmallick/chrome-summarizer **Repository:**
https://github.com/aadilmallick/chrome-summarizer

### Motivation

Reading long articles and documents is time-consuming. The Chrome Summarization
API (browser AI features) enables local text summarization. Creating a
context-menu integration would make summarization instantly accessible.

### Tech Stack

- TypeScript
- Chrome Extension APIs (Manifest V3)
- Chrome AI/Summarization API
- Context Menu API

### Result

A Chrome extension that adds text summarization to the browser context menu.
Leverages built-in browser AI capabilities to provide instant summaries of
selected text without external API calls.

---

## Pixel Art Generator

**Demo:** https://pixel-art-generator.deno.dev/ **Repository:**
https://github.com/aadilmallick/pixel-art-generator

### Motivation

Pixel art creation tools often require downloads or accounts. Building a simple
web-based pixel art tool with Deno would provide an accessible creative outlet
while exploring Deno's web capabilities.

### Tech Stack

- TypeScript
- Deno
- HTML Canvas API
- CSS

### Result

A web-based pixel art creation tool deployed on Deno Deploy. Provides a
grid-based drawing interface for creating and exporting pixel art directly in
the browser.

---

## CloudNotes

**Demo:** https://cloudnotes-snowy.vercel.app **Repository:**
https://github.com/aadilmallick/cloudnotes

### Motivation

Local note-taking apps lack cross-device sync. Cloud solutions often require
subscriptions. Building a note storage app with SQLite and Turso would provide
free cloud sync with the simplicity of SQL.

### Tech Stack

- TypeScript
- Next.js
- SQLite
- Turso (distributed SQLite)
- CSS

### Result

A cloud-based note storage application using SQLite and Turso for database sync.
Provides free cross-device note synchronization with a simple, responsive
interface.

---

## Whisper Streamlit

**Demo:** https://github.com/aadilmallick/whisper-streamlit **Repository:**
https://github.com/aadilmallick/whisper-streamlit

### Motivation

Transcribing audio files typically requires cloud services with privacy concerns
and costs. Running Whisper locally with a simple interface would enable private,
free audio transcription and AI summarization.

### Tech Stack

- Python
- Streamlit
- OpenAI Whisper
- AI summarization APIs

### Result

A Streamlit application for local audio transcription using Whisper, with
integrated AI summarization capabilities. Provides privacy-focused audio-to-text
conversion with post-processing options.

---

## AI Git Commit Message Generator

**Demo:** https://github.com/aadilmallick/ai-git-commit-message-generator
**Repository:** https://github.com/aadilmallick/ai-git-commit-message-generator

### Motivation

Writing good commit messages is time-consuming and often neglected. An AI tool
that generates meaningful commit messages from git diffs would improve commit
quality and save developer time.

### Tech Stack

- TypeScript/JavaScript
- Git diff parsing
- AI/LLM integration (OpenAI/Anthropic API)
- Web interface

### Result

A web application that analyzes git diff output and generates contextual,
meaningful commit messages using AI. Helps developers maintain better version
control practices with minimal effort.

---

## 10000 Hours Extension

**Demo:** https://github.com/aadilmallick/10000-hours-extension **Repository:**
https://github.com/aadilmallick/10000-hours-extension

### Motivation

The 10,000-hour rule suggests mastery requires extensive practice. Tracking
progress toward this goal manually is tedious. A Chrome extension could automate
time tracking for specific activities.

### Tech Stack

- TypeScript
- Chrome Extension APIs
- Local storage
- Data visualization

### Result

A Chrome extension that tracks time spent on websites or activities toward the
10,000-hour mastery goal. Provides progress visualization and helps users stay
motivated in skill development.

---

## CloneCalidraw

**Demo:** https://github.com/aadilmallick/cloneclalidraw **Repository:**
https://github.com/aadilmallick/cloneclalidraw

### Motivation

Building a clone of Excalidraw would provide deep learning in canvas
manipulation, collaborative features, and complex UI state management while
creating a useful whiteboarding tool.

### Tech Stack

- TypeScript
- HTML Canvas API
- React
- Collaborative editing (likely WebSockets/WebRTC)

### Result

A functional clone of Excalidraw's core features, implementing a virtual
collaborative whiteboard with drawing tools, shape creation, and basic
collaboration capabilities.

---

## Summary Statistics

**Total Projects:** 30 **Primary Languages:** TypeScript (27 projects),
JavaScript (20 projects), HTML/CSS (nearly all) **Common Themes:**

- Browser APIs and PWA capabilities
- Developer productivity tools
- Chrome extensions
- AI/LLM integration
- Creative tools (music, art, writing)
- Educational resources

**Notable Achievements:**

- Won "Best of Gemini API Usage" at William & Mary hackathon (VibeResume)
- Published multiple Chrome extensions on the Chrome Web Store
- Deployed applications on Netlify, Vercel, Fly.io, and Deno Deploy
- Created comprehensive learning resources (French grammar, Vanilla JS recipes,
  personal notes)
