# Conduit — Re-frame RealWorld Learning Project

Conduit is a ClojureScript/Re-frame implementation of the [RealWorld](https://github.com/gothinkster/realworld) demo application. It is a learning project for building a realistic SPA with authentication, article feeds, profiles, comments, pagination, routing, and API-backed state transitions.

The RealWorld project is useful because every implementation follows the same product specification, making it easier to compare how different frontend frameworks solve the same problems.

## Learning Goals

This project helped me practice:

- Building a non-trivial ClojureScript SPA with Reagent and Re-frame
- Modeling user authentication state
- Fetching and mutating remote API data from Re-frame events
- Structuring app state in `app-db`
- Deriving UI data with subscriptions
- Handling route changes with Bidi and Pushy
- Rendering CRUD-style screens in Reagent
- Working with forms, validation-like UI state, pagination, comments, and profile pages
- Using Shadow CLJS for development and release builds
- Adding a minimal ClojureScript test runner setup

## Tech Stack

- **Language:** ClojureScript
- **UI:** Reagent, React 16
- **State management:** Re-frame
- **Build tool:** Shadow CLJS
- **Routing:** Bidi + Pushy
- **HTTP:** `day8.re-frame/http-fx`, `cljs-ajax`
- **Debugging:** binaryage devtools
- **Tests:** `cljs.test` with a Doo-style runner namespace

## Application Domain

Conduit is a Medium-like article application.

Features represented in the codebase include:

- Home/global feed
- Article listing and pagination
- Article detail pages
- Article create/edit flows
- Tags
- Comments
- User login and registration
- Current user/session persistence
- Profile pages
- Favoriting and following-style interactions

## Architecture Overview

The app follows the Re-frame loop:

```text
view event -> dispatch -> event handler -> effects/app-db -> subscriptions -> Reagent views
```

### Entry Point

Application entry point: [`src/conduit/core.cljs`](src/conduit/core.cljs)

Shadow CLJS calls:

```clojure
conduit.core/init
```

The browser loads compiled JavaScript from:

```text
public/js/main.js
```

through [`public/index.html`](public/index.html).

### Routing

Router: [`src/conduit/router.cljs`](src/conduit/router.cljs)

Routing is implemented with:

- **Bidi** for route definitions and matching
- **Pushy** for browser history integration

Route changes are converted into Re-frame events so the rest of the app can react through state updates.

### State And Events

Important files:

- [`src/conduit/db.cljs`](src/conduit/db.cljs) — default app-db shape and local storage helpers
- [`src/conduit/events.cljs`](src/conduit/events.cljs) — Re-frame events, HTTP effects, auth/data workflows
- [`src/conduit/subs.cljs`](src/conduit/subs.cljs) — subscriptions and derived data
- [`src/conduit/views.cljs`](src/conduit/views.cljs) — Reagent views/components

This project keeps most of the application in a compact namespace set, which makes it approachable for studying the whole Re-frame flow end to end.

## Project Structure

```text
.
├── package.json          # npm scripts and JavaScript dependencies
├── shadow-cljs.edn       # Shadow CLJS build and ClojureScript deps
├── public/
│   └── index.html        # Browser HTML shell
├── src/conduit/
│   ├── core.cljs         # Application bootstrap
│   ├── router.cljs       # Routes and browser-history integration
│   ├── db.cljs           # Initial app-db/local storage helpers
│   ├── events.cljs       # Re-frame events and effects
│   ├── subs.cljs         # Re-frame subscriptions
│   └── views.cljs        # UI components and pages
└── test/
    ├── runner.cljs       # Test runner namespace
    └── core_test.cljs    # Minimal sample test
```

## Running Locally

### Prerequisites

- Java/JDK
- Node.js
- npm or Yarn

### Install Dependencies

```bash
yarn install
```

or:

```bash
npm install
```

### Start Development Server

```bash
yarn dev
```

or:

```bash
npm run dev
```

Then open:

```text
http://localhost:3000
```

### Start Shadow CLJS Server Only

```bash
yarn server
```

or:

```bash
npm run server
```

### Production Build

```bash
yarn release
```

or:

```bash
npm run release
```

### Clean Build Artifacts

```bash
yarn clean
```

or:

```bash
npm run clean
```

On Windows:

```bash
npm run clean-win
```

## Tests

The repository contains a minimal ClojureScript test setup under [`test`](test), but `package.json` does not currently define a test script.

Relevant files:

- [`test/runner.cljs`](test/runner.cljs)
- [`test/core_test.cljs`](test/core_test.cljs)

## Notes For Future Study

Useful follow-up exercises:

- Add explicit npm/Yarn test scripts.
- Split large view/event namespaces into feature modules.
- Add tests for event handlers and subscriptions.
- Compare this implementation to other RealWorld implementations.
- Update older dependencies if continuing development.
- Add local API configuration notes for whichever RealWorld backend is used.

## Git / Remote Publishing

This project is already a local Git repository. Its `origin` should point to your learning copy at `spleen1334/conduit`.

Option A — replace `origin`:

```bash
git branch -M main
git remote set-url origin git@github.com:spleen1334/conduit.git
git push -u origin main
```

Option B — keep upstream and add your own remote:

```bash
git remote rename origin upstream
git remote add origin git@github.com:spleen1334/conduit.git
git push -u origin main
```

Before pushing, confirm `package.json` points to `https://github.com/spleen1334/conduit.git`.

### Suggested GitHub Topics

Add these repository topics on GitHub after publishing:

```text
clojure, clojurescript, re-frame, reagent, realworld, shadow-cljs, single-page-app, learning-project
```

## Status

This is a personal ClojureScript learning project based on the RealWorld application idea. It is intended for study, comparison, and experimentation rather than production use.
