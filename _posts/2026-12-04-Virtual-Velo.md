---
layout: post
title: Virtual-Velo - Ride Anywhere in the World from Home
date: 2026-12-04 09:00:00 -0500
img: "posts/virtual-velo/mockup-b-docked-photo.png"
description: Virtual-Velo, a home bike-trainer app built on Google Street View, and a worked example of the AI-native SDLC # Add post description (optional)
fig-caption: # Add figcaption (optional)
tags: [Node.js, Google Maps, IoT, ESP8266, Claude Code, AI, SDLC]
---

Bike touring is a great way to see the world, but many people can't do it. Age, health, weather and travel limits get in the way. The COVID-19 years made this obvious: borders closed, and a lot of us were stuck at home looking at the same four walls.

Virtual-Velo is my answer to that. Put a stationary bike-trainer in front of a laptop, pick a place on the map, and pedal. Each pedal stroke moves you forward through Google Street View, as if you were riding the real road.

![Virtual-Velo Home and Journey]({{ site.baseurl }}/assets/img/posts/virtual-velo/mockup-b-docked-photo.png)

## What it does

The app runs on your own computer and opens in Chrome. It has three pages:

* **Home**: how to set up the trainer, the address for the sensor board, and help with problems.
* **Journey**: a map with suggested start points (mine are in Kagawa, Japan). Pick one, continue your last ride, or click any road to drop a pin and start there.
* **Ride**: a split view with a navigation map and your rider icon on the left, and a large Street View panorama on the right, with distance and time for the ride.

Steering is simple: drag the view, use the Left and Right buttons, or the arrow keys. Every forward event moves the panorama to the next Street View link closest to your heading. Your last position is kept in the browser, so a refresh or restart resumes the ride where you stopped.

![Ride view with Street View]({{ site.baseurl }}/assets/img/posts/virtual-velo/ride-view.png)

## The hardware: an ESP8266 and a bike

The "pedal" part is a small ESP8266 NodeMCU board fitted to the trainer. On each pedal stroke it sends an HTTP `POST /forward` to the app over the local network. The server answers 204 and pushes `{"type":"forward"}` over a WebSocket to every open Ride page, which then steps the panorama.

```mermaid
flowchart LR
  Trainer[Bike-trainer] --> ESP[ESP8266 NodeMCU]
  ESP -- "POST /forward" --> Server["Express + ws"]
  Server -- "WebSocket" --> Ride[Ride page in Chrome]
  Ride -- "Maps JS API" --> Google[(Google Street View)]
  Ride -- "last position" --> LS[(localStorage)]
```

No board? You can ride with the keyboard, or fake the pedal from a terminal:

```bash
curl -X POST http://localhost:3000/forward
```

The firmware is in a separate repo: [trailblazer-bike-esp8266](https://github.com/iandrosov/trailblazer-bike-esp8266). On localhost, a step completes in roughly 150 ms from the `POST` to the new panorama, which feels immediate on the bike. A real board on another machine is still to be tested.

![Complete setup with bike-trainer]({{ site.baseurl }}/assets/img/posts/virtual-velo/home-setup.png)

## Tech stack

I kept it deliberately small, carried over from my earlier `trailblazer-bike-web` prototype:

| Part      | Choice                                                     |
| --------- | ---------------------------------------------------------- |
| Server    | Node.js 22, Express 4, `ws` for WebSocket                  |
| Pages     | EJS templates served by the server                         |
| Front end | Plain JavaScript ES modules, no framework, no build step   |
| Styles    | Pico CSS and brand fonts, self-hosted                      |
| Maps      | Google Maps JavaScript API (map and Street View)           |
| Storage   | Browser `localStorage` only, no database                   |
| Tests     | Vitest (unit and server), Playwright (end to end)          |

Google Maps is the only external script. Everything else is self-hosted, and configuration comes from environment variables (`PORT`, `MAP_API_KEY`), never from committed files. Without a Maps key the app still works, but maps are darkened and show a "for development purposes only" watermark.

Getting started takes four commands:

```bash
git clone https://github.com/iandrosov/virtual-velo.git
cd virtual-velo
npm install
npm start
```

## The other point of the project: an AI-native SDLC

Virtual-Velo is also a working demonstration of the phases of the [AI-native SDLC Playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) from Anthropic. I built it with Claude Code, and I wanted every phase (Plan, Design, Build, Test, Deploy, Maintain) to leave a written trail that both a person and an AI agent can pick up cold.

The repo is organised around that idea:

* `docs/spec.md`: what the product is and does today. Read first.
* `docs/changes/<branch>/intent.md` and `plan.md`: one folder per change, holding what the change is for and how it gets built.
* `docs/STATUS.md`: what is done, with test results.
* `docs/STANDARDS.md`, `docs/REVIEW.md`, `docs/BRAND.md`: coding standards, review checklist, look and feel.
* `AGENTS.md`: the short entry point that tells the agent where everything is.

A few things worked well:

**Intent before code.** The MVP `intent.md` was refined in an interview with the agent: users, steering, persistence, the device link, behaviour without a Maps key, and, just as important, a list of what is *not* in the MVP (sign-in, saved rides, group rides, device pairing). The plan was approved before any code was written.

**Design by comparison.** Rather than describe the look, I had three Home and Journey mockups built as static HTML (classic, docked, map-first), picked mockup B, then swapped its hero map for a real photo. The choice is recorded in the spec so the build had a concrete target.

**One command for every check.** A later change added `npm run check`, which fails if any of these fail: Prettier, ESLint (cyclomatic complexity of at most 15, plus Node.js and accessibility rules on the templates), `tsc` in strict `checkJs` mode, gitleaks, unit tests with at least 70% coverage, and the Playwright end-to-end tests. The rule in `AGENTS.md` is blunt: don't weaken a check to make it pass, ask first.

**Tests that run offline.** The end-to-end suite uses a fake Google Maps, so it needs no key and no network. One opt-in smoke test runs against the real thing. At the MVP milestone that was 23 of 23 unit and server tests, 30 of 30 end-to-end tests, and the live smoke test, all passing.

**Docs are part of the change.** When a change lands, `docs/spec.md` is updated to describe the product including it, and `docs/IMPROVE.md` closes the loop: at Deploy, look at what went wrong, and if a mistake happened twice, put the fix in the rules or the checks so the next round starts better.

## Known limits

I would rather state these than hide them:

* Latest Chrome on desktop only. No Safari, Firefox or mobile layout.
* No device security. Anyone on your network can send `POST /forward`, and there is no pairing or connection indicator.
* One user, local only: no accounts, saved rides or route history.
* On some roads Street View can't move. Turn, or pick another start.
* Not yet tested by hand on Windows, or with a real ESP8266 from another machine on the network.

## What is next

Sign-in and user registration (which brings a database and credential storage), saved routes and a record of places visited, shared rides, and support for more browsers. Each of these gets its own `intent.md` first.

## Conclusion

Virtual-Velo started from a simple wish: let anyone with a bike-trainer ride the world from home. It turned into a useful testbed for a way of working where intent, specs, standards and checks are written down, and the agent follows them. The code is open on GitHub, so try it, ride somewhere nice, and tell me what breaks.

* [Virtual-Velo on GitHub](https://github.com/iandrosov/virtual-velo)
* [ESP8266 sensor board firmware](https://github.com/iandrosov/trailblazer-bike-esp8266)
* [AI-native SDLC Playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)
