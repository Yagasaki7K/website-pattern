# website-pattern

Anderson Marlon's code pattern, documented for future reference by coding agents
(and humans). Follow this pattern in every new project and every frontend code
change, unless Anderson explicitly asks for something different in that task.

In an existing project, respect the structure and conventions already there and
apply this pattern to what you create or change. Never migrate the stack, router
or styling library on your own initiative.

## Overview

The stack is deliberately simple. The framework is chosen by project size, the
styling is always `styled-components` with a single styled root per component,
colors come from global CSS variables, every component is born responsive, and
dependencies are only added when the project actually needs them.

Core rules that apply everywhere:

- **TypeScript + React** in every frontend.
- **styled-components** is the only styling solution. Do not add Tailwind, CSS
  Modules, Sass, shadcn/ui, MUI, Chakra or any other styling/UI library without
  a real need or an explicit request from Anderson.
- **Icons:** `lucide-react`. No other icon library and no emoji as an icon
  unless Anderson asks.
- **Toasts/popups:** `sonner`, only if the project really has that kind of
  notice. Do not install it by default.
- **Package manager:** Bun.
- **No dependency "because it is common in examples".** Every dependency needs
  a reason in the project.
- **Simple, direct code** beats generic architecture. Do not create an
  abstraction, custom hook or new file without a concrete need.
- If it is not clear whether the project is a single landing page or something
  with several pages, **ask before creating the structure** — that answer
  decides between Vite and Next.js.

## Decision table

| Case | Stack |
| --- | --- |
| Single landing page | **Vite** + React + TypeScript + styled-components |
| Project with several pages | **Next.js with Pages Router** + React + TypeScript + styled-components |
| Mobile app (APK) | **Capacitor** shell (Anderson may call it "Composer" — he means Capacitor) + **PWA, offline-first** |
| Desktop software (Windows/macOS/Linux) | **Pake** wrapping the web app |

Notes:

- **Do not use the Next.js App Router** in a new project unless Anderson asks.
  Pages Router is the standard.
- Pake only produces desktop builds (macOS/Windows/Linux); it does not generate
  an APK. Android is always Capacitor.
- A real installable APK is preferred over asking end users to install a PWA
  manually — people without technical knowledge struggle with PWA installation.
  The PWA still matters as the offline-first layer of the web app itself.

## Stack 1 — Landing page (Vite)

For a single-page site: Vite + React + TypeScript + styled-components.

Typical structure:

```text
src/
  components/            # reusable components
    details/             # style-only files shared by several contexts
      <Context>Details.ts
  App.tsx
  main.tsx
  styles/                # global styles + CSS variables
public/
index.html
```

- One-off components keep their `<Name>Details` styled root in the same file
  (see "Where the Details lives").
- Reused components live in `src/components/`.
- Global CSS variables are defined once in the global style (see "Global CSS
  variables").

## Stack 2 — Multi-page project (Next.js, Pages Router)

For anything with several pages: Next.js **Pages Router** + React + TypeScript
+ styled-components.

Typical structure:

```text
src/
  components/            # reusable components
    details/             # style-only files shared by several pages/contexts
      BlogPagesDetails.ts
      ArticleDetails.ts
  pages/                 # Pages Router routes
  styles/                # global styles + CSS variables
public/
```

- Routes are files under `pages/` (Pages Router). Do not introduce `app/`
  (App Router) routes in a new project without Anderson asking.
- Shared page layouts (e.g. every blog article page) share one style-only file
  in `src/components/details/`, imported by each page instead of duplicating
  CSS per page.
- Internal navigation uses `next/link`.

## Stack 3 — Mobile (Capacitor + PWA, offline-first)

- **Capacitor** produces the Android APK. Anderson sometimes calls it
  "Composer" — that always means Capacitor.
- The web app is also a **PWA with offline-first behavior**, so it keeps
  working without a connection.
- Reference implementation: `app-pakehub`, where Android is a Capacitor shell
  with `server.url` pointing at the live site (a native WebView loading the
  site), built on GitHub Actions. That approach was chosen over Bubblewrap/TWA
  (which requires `assetlinks.json` on the domain) and over Tauri 2 mobile
  (heavier).
- **Release signing:** a single keystore kept in GitHub Actions secrets (the
  four `ANDROID_*` secrets), with a backup outside GitHub. The keystore and
  secrets are created by Anderson; without them the Android jobs fail at
  `Configure release signing`. Never commit a keystore or secret values to the
  repository.
- An offline/error screen path (`server.errorPath`) covers the no-connection
  case in the shell.

## Stack 4 — Desktop software (Pake)

- **Pake** wraps the web app into desktop installers for Windows, macOS and
  Linux. Reference implementation: `app-pakehub` (Pake desktop builds driven
  by GitHub Actions workflows, e.g. `build-app.yaml` / `orchestrator.yaml`).
- Build workflows for installers/APKs are **manual only** (`workflow_dispatch`),
  never triggered on every commit — full builds are slow and expensive.
- **Downloads:** built binaries are committed back into the repository under
  `src/download/`, mirrored in `public/download/` so the site can serve them,
  and the download links in the UI point at those files. When a new version is
  published, verify every download link (Windows/macOS/Linux/Android) points
  at the current version — stale version links are a recurring bug.
- No full build and no release without Anderson explicitly asking for one.
- A release should exist even if some app/platform build fails, simply without
  the link for whatever failed — never pass off an old asset as the new one.

## styled-components rules

### One styled root per component: `<Name>Details`

Every component or page has **one single styled root**, named after the
component or context and ending in `Details`, normally a `styled.div`:

```tsx
const NavigationDetails = styled.div`
    /* all of the component's CSS lives in here */
`;
```

Name examples: `NavigationDetails`, `ArticleDetails`, `CookieDetails`,
`BlogPagesDetails`.

**Never fragment the style into one styled variable per internal part.** Do not
write:

```tsx
// Do NOT do this
const Navigation = styled.nav``;
const SearchForm = styled.form``;
const SearchInput = styled.input``;
const SearchButton = styled.button``;
const MenuItem = styled.li``;
```

Internal parts are plain HTML elements in the JSX, with `className` for
structural blocks and the semantic tag when the tag already identifies the
element (`nav`, `form`, `input`, `button`, `a`, `p`, `h1`, `img`, `li`, ...).
All of their CSS is **nested inside the `Details` root**, cascading and
mirroring the JSX hierarchy: child inside parent, grandchild inside child, and
so on.

```tsx
const NavigationDetails = styled.div`
    display: flex;
    align-items: center;
    justify-content: space-between;

    nav {
        ul {
            display: flex;
            gap: 1rem;

            li {
                a {
                    color: var(--font);
                    text-decoration: none;

                    &:hover {
                        color: var(--red);
                    }
                }
            }
        }
    }

    .search {
        form {
            display: flex;
            gap: 0.5rem;

            input {
                padding: 0.5rem 1rem;
                border: 1px solid var(--border);
                border-radius: 0.5rem;
            }

            button {
                padding: 0.5rem 1rem;
                cursor: pointer;
            }
        }
    }

    @media (max-width: 768px) {
        flex-direction: column;

        .search {
            width: 100%;

            form {
                input {
                    flex: 1;
                    min-width: 0;
                }
            }
        }
    }
`;
```

And the JSX uses that single root, with everything inside it:

```tsx
<NavigationDetails>
    <nav>
        <ul>
            <li>
                <a href="/">Home</a>
            </li>
        </ul>
    </nav>

    <div className="search">
        <form>
            <input type="search" placeholder="Search" />
            <button type="submit">Search</button>
        </form>
    </div>
</NavigationDetails>
```

### How to write the CSS inside the Details

- **Hierarchy identical to the JSX.** If the JSX is
  `.card > .details > .tags > span`, the CSS nests `span` inside `.tags`,
  inside `.details`, inside `.card`. Reading the CSS shows the screen's
  structure.
- **Classes for blocks, tags for elements.** Structural blocks get a short,
  descriptive `className` (`.card`, `.header`, `.buttons`, `.leftContent`,
  `.rightContent`). Elements identifiable by their tag are styled by tag
  (`h1`, `p`, `a`, `img`, `button`, `span`, `li`, `table`). No Tailwind-style
  utility classes, no BEM.
- **Media query inside the selector it changes**, right after that selector's
  base properties — not in a separate block at the end of the file. The most
  used breakpoints are `1024px` and `768px`; adjust when the component needs a
  different cut.
- **Colors via global CSS variables** (see next section). Do not scatter raw
  hex values through components and do not introduce a `ThemeProvider` without
  a need.
- **Sizes in `rem`** for spacing and font size, with `%` and `max-width` for
  widths that must shrink. Avoid large fixed widths without `max-width: 100%`
  and fixed heights on blocks containing text — that is what breaks on smaller
  screens.
- **States nested with `&`**: `&:hover`, `&:nth-child(even)`, etc., inside the
  selector that owns the state.
- **No inline styles**, except for a truly dynamic value that cannot be
  expressed in styled-components.
- **Formatting:** CSS indented with 4 spaces per nesting level, a blank line
  separating property groups and nested blocks, as in the examples here. If
  the project already has Prettier or another config, follow the project's
  config and do not reformat whole files on your own.

Real example of the pattern, condensed from an `ArticleDetails`:

```tsx
const ArticleDetails = styled.div`
    display: flex;
    justify-content: center;
    align-items: center;

    margin-top: 2rem;

    .card {
        width: 50rem;
        max-width: 94%;
        margin-bottom: 2rem;
        display: flex;
        flex-direction: column;

        .details {
            display: flex;
            align-items: center;
            text-align: center;
            justify-content: space-between;

            @media (max-width: 768px) {
                flex-direction: column;
            }

            .tags {
                display: flex;
                flex-direction: row;
                gap: 0.5rem;

                @media (max-width: 768px) {
                    display: none;
                }

                span {
                    background: var(--background-alt);
                    border: 1px solid var(--border);
                    border-radius: 0.2rem;
                    color: var(--font);
                    font-size: 0.8rem;
                    text-transform: uppercase;
                    padding: 0.5rem 1rem;
                }
            }
        }

        h1 {
            margin-top: 1rem;
            font-weight: 800;
            color: var(--header);
            font-size: 2.5rem;
            line-height: 1.35;
        }

        p {
            font-size: 18px;
            line-height: 1.5;
            color: var(--font);
            margin-top: 2rem;

            @media (max-width: 768px) {
                font-size: 1.1rem;
            }
        }
    }
`;
```

### Where the Details lives

- **One-off component, not reused:** the `<Name>Details` stays in the same file
  as the component, after the imports and before the component. File order:
  imports, `Details`, component, `export default`.
- **Component reused across pages:** the component lives in `src/components/`.
  It still has a single `<Name>Details` root with everything nested inside.
  Reuse is never a reason to fragment the style.
- **Style only, no component of its own:** when the file is just the style,
  reused by several pages or contexts, it lives in `src/components/details/`
  as `src/components/details/<Context>Details.ts`, named after the shared
  context, and is imported and used inside a component or page instead of
  duplicating the CSS on each page. Example: blog pages sharing the same
  article layout use `src/components/details/BlogPagesDetails.ts`; one specific
  article uses `src/components/details/ArticleDetails.ts`.

One-off component example, style in the same file:

```tsx
import { useEffect, useState } from "react";
import styled from "styled-components";
import Link from "next/link";

const CookieDetails = styled.div`
    position: fixed;
    bottom: 0;
    left: 50%;
    transform: translateX(-50%);
    width: min(62rem, 100%);
    background: var(--black);
    color: var(--white);
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    z-index: 3;
    border-radius: 10px 10px 0 0;
    padding: 1.5rem 2rem;

    .header {
        display: flex;
        align-items: center;
        gap: 2rem;
        width: 100%;

        img {
            width: 100px;
        }

        .title {
            flex: 1;
            min-width: 0;

            h1 {
                font-size: 1.2rem;
            }

            p {
                margin-top: 1rem;
                font-size: 0.9rem;
                line-height: 1.5;

                a {
                    color: var(--red);
                    text-decoration: underline;
                }
            }
        }
    }

    .buttons {
        display: flex;
        justify-content: center;
        align-items: center;
        flex-wrap: wrap;
        gap: 0.75rem;
        margin-top: 1rem;

        button {
            padding: 0.5rem 1.25rem;
            font-size: 1rem;
            font-weight: bold;
            background: var(--white);
            color: var(--black);
            border: none;
            border-radius: 15px;
            cursor: pointer;
            transition: all 0.3s ease;

            &:hover {
                color: var(--red);
                transform: scale(1.05);
            }
        }
    }

    @media (max-width: 768px) {
        padding: 1.5rem 1rem;
        border-radius: 0;

        .header {
            flex-direction: column;
            text-align: center;
            gap: 1rem;

            img {
                width: 72px;
            }
        }

        .buttons {
            width: 100%;

            button {
                flex: 1 1 9rem;
            }
        }
    }
`;

const Cookies = () => {
    const [showCookies, setShowCookies] = useState(true);

    useEffect(() => {
        if (localStorage.getItem("cookiesAccepted")) {
            setShowCookies(false);
        }
    }, []);

    return showCookies && <CookieDetails>{/* content */}</CookieDetails>;
};

export default Cookies;
```

### Components

- Functional component with hooks, in the form
  `const Name = () => { ... }` with `export default Name`, unless the project
  already uses another format.
- Handlers named descriptively after what they do (e.g.
  `getInfosAboutCookies`, `turnOffCookies`) instead of loose logic inside the
  JSX when it is more than one line.
- Keep HTML semantics even with all styling on the root: a real `button` for
  buttons, `form` for forms, `nav` for navigation, `alt` on images, `label`
  on search/form fields.

## Global CSS variables

Colors are global CSS variables, defined once in the project's global style
and referenced everywhere as `var(--...)`. The standard set:

```css
:root {
    --background: /* page background */;
    --background-alt: /* alternate surface, e.g. tags/cards */;
    --border: /* borders and dividers */;
    --font: /* body text */;
    --header: /* headings */;
    --red: /* accent */;
    --black: /* near-black surfaces/text */;
    --white: /* near-white surfaces/text */;
}
```

- Components reference the variables (`color: var(--font)`,
  `border: 1px solid var(--border)`, `background: var(--background-alt)`).
- Do not repeat raw hex values through components.
- Do not introduce a styled-components `ThemeProvider` without a real need;
  CSS variables are the theming mechanism.

## Responsiveness

- Every component is born responsive: check at least desktop, tablet (around
  `768px`) and small phone (around `360px` and `320px`).
- Container width is `width` with `max-width`, or `width: min(<value>, 100%)`
  — never a fixed value wider than the screen. A flex child containing text
  gets `flex: 1` and `min-width: 0` so it can shrink instead of overflowing
  its parent.
- No fixed height on a block with wrapping text: use `height: auto` and let
  the content define the height.
- A row of items that may not fit uses `flex-wrap: wrap` with `gap`, and stacks
  with `flex-direction: column` on very small screens.
- Consider `box-sizing: border-box` on the component so `width: 100%` plus
  padding does not overflow the screen, even if the project does not set it
  globally.
- Breakpoints: `1024px` and `768px` are the most used; media queries live
  inside the selector they change (see styled-components rules).

## Commits

Changelog-style semantic prefix, exactly one of:

```text
Added: <item>
Update: <item>
Removed: <item>
```

- Different types in the same commit are joined with ` + `, e.g.
  `Removed: featureY + Update: featureX`.
- Description in English.
- By default, do not commit or push in Anderson's place: deliver the ready
  command and let him run it, unless he explicitly asks otherwise:

  ```bash
  git add . && git commit -am "<message>" && git push
  ```

## Dependency auto-update module (automódulo)

Every new project gets `.github/workflows/bun-update.yaml`, **identical** to
the one in the existing repositories (check an existing repo before writing
it — same file name, same configuration). It is the module Anderson's update
script reads to update dependencies automatically (with Bun):

```yaml
name: Update Dependencies

on:
  schedule:
    - cron: "0 12 * * *"
  workflow_dispatch: # permite rodar manualmente na aba Actions

permissions:
  contents: write

jobs:
  update:
    uses: Yagasaki7K/script-update/.github/workflows/update-dependencies.yml@main
```

- Daily cron (`0 12 * * *`) plus manual `workflow_dispatch`.
- `permissions: contents: write` so the reusable workflow can commit the
  updates.
- The actual update logic lives in the reusable workflow
  `Yagasaki7K/script-update/.github/workflows/update-dependencies.yml@main`;
  each project only carries this caller file.
- This automatic workflow is the exception: installer/APK build workflows stay
  manual-only (see Desktop/Mobile sections).

## Deploy (Vercel)

- Web projects deploy on **Vercel**, from the repository's main branch.
- Before reporting a change as done, verify it is actually live and correct in
  production (open the deployed page/URL and check the real content) — a
  successful push is not proof the deploy served the new version.
- User-facing links always use the project's real domain, never the raw
  `*.vercel.app` preview/production URL.
- Secrets and environment variables live in Vercel/GitHub secrets (and
  Anderson's private secrets repository), never committed to the project repo
  and never written into documentation or memory.

## Checklist for agents

Before creating or changing code in one of Anderson's projects:

- [ ] Landing page or multi-page? Vite for a single landing page, Next.js
      **Pages Router** for several pages. If unclear, ask first.
- [ ] Mobile? Capacitor (a.k.a. "Composer") for the APK + offline-first PWA.
      Desktop? Pake. Never expect Pake to produce an APK.
- [ ] Bun as package manager.
- [ ] styled-components only — no Tailwind/CSS Modules/Sass/UI kits without a
      real need or explicit request.
- [ ] Exactly one styled root per component/page, named `<Name>Details`, with
      all internal CSS nested in cascade mirroring the JSX. No per-part styled
      variables.
- [ ] Classes for structural blocks, semantic tags for elements; no utility
      classes, no BEM, no inline styles (except truly dynamic values).
- [ ] Colors only via global CSS variables (`--background`, `--background-alt`,
      `--border`, `--font`, `--header`, `--red`, `--black`, `--white`); no raw
      hex scattered in components, no `ThemeProvider` without need.
- [ ] Media queries inside the selector they change; breakpoints `1024px` /
      `768px` by default.
- [ ] Responsive from birth: verified at desktop, ~768px, ~360px and ~320px;
      `width` + `max-width` (or `min(...)`), `flex: 1` + `min-width: 0` on text
      flex children, no fixed heights on text blocks, `flex-wrap: wrap` where
      items may not fit.
- [ ] Reused component in `src/components/`; shared style-only file in
      `src/components/details/<Context>Details.ts`; one-off component keeps its
      `Details` in the same file (imports → Details → component →
      `export default`).
- [ ] Functional components with hooks, `const Name = () => {}`, descriptive
      handler names, semantic HTML (`button`, `form`, `nav`, `alt`, `label`).
- [ ] Icons from `lucide-react`; `sonner` only if the project has toasts; every
      new dependency justified.
- [ ] Existing project: respect its current structure/conventions; apply the
      pattern to what you touch; never migrate stack/router/styling unasked.
- [ ] New project includes `.github/workflows/bun-update.yaml` identical to the
      existing repos.
- [ ] Installer/APK builds are manual-only workflows; downloads committed to
      `src/download/` mirrored in `public/download/`, links verified against
      the current version; no full build/release without Anderson asking.
- [ ] Android signing keystore/secrets only in GitHub Actions secrets (created
      by Anderson, backed up outside GitHub); no secrets in the repo, docs or
      memory.
- [ ] Commit message `Added:` / `Update:` / `Removed:` (joined with ` + ` when
      mixed), description in English; deliver the ready
      `git add . && git commit -am "..." && git push` command instead of
      committing for him, unless he explicitly asks.
- [ ] After deploy, verify production on Vercel with the real domain before
      reporting done.
