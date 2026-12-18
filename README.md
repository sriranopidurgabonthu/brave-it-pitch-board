# Brave It Pitch Board

A single-page Pitch Board for the Brave It hackathon.

**Live site:** https://brave-it-pitch-board.vercel.app

## What the app does

- **Clients:** add and track client workspaces, with notes and status.
- **Daily log:** record tasks, location and status, and attach a photo.
- **Guide:** ask an offline helper common questions about the pitch, and get next steps.
- **Playbook:** read the plan from the hackathon playbook.

## How it works

- The whole app is one file: `index.html`. It has no build step.
- All data stays in your browser in `localStorage`. Nothing is sent to a server.
- A push to `main` deploys the site to Vercel automatically.
