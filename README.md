# TutoTuto

**English** | [日本語](README.ja.md)

**Study first. Scroll later.**

TutoTuto is a learning app that connects worksheet practice with time for social media. Import a PDF or saved image, write your answers, and review AI feedback. After grading, open a social media link you have set up and keep track of time with the timer.

[Open TutoTuto](https://thousandsofties.github.io/TutoTuto/) · [Usage guide (Japanese)](USAGE.md)

## Introduction video

45 seconds · English · Music, no narration

https://github.com/user-attachments/assets/643d1f95-01b8-4056-b9c9-1ce8acca30cf

[Try TutoTuto in your browser](https://thousandsofties.github.io/TutoTuto/)

## Features

- **Use your own materials:** import PDFs and saved image files. To use a paper handout, take a photo with your phone or tablet's camera app, save it, and import the image. TutoTuto does not take photos itself.
- **Write on your worksheets:** use handwriting or text input, switch between A/B pages, and work with a split view.
- **Check answers with AI:** select the area containing the question and your answer, then review correctness and explanations.
- **Ask follow-up questions:** ask about an explanation, branch a conversation, and revisit saved history. Markdown and mathematical notation are supported.
- **Try without signing in:** successful grading and follow-up answers share a browser-local allowance of 100 per month on Free or 500 on Premium. Opening a PDF removes usage logs outside the current month, Japan time, and the worksheet shows the remaining allowance. Failed requests do not count.
- **Move from study to social time:** open configured social media links after grading and follow the countdown timer. The timer tracks time; it does not block other apps on your device.
- **Choose your language:** the app supports English and Japanese, Google sign-in, and paid-plan integration.

Materials, annotations, grading history, and follow-up questions are stored in your browser's IndexedDB database, `TutoTutoDB`. Clearing site data removes these records. AI grading requires an internet connection.

## Solving problems across pages

Selecting a problem opens the answer sheet (B) full screen with the entire selection. Use the split button at the top left to see the PDF (A) on the left and your answer on the right. Press it again to swap sides. The A/B button returns to the answer from split view and switches between the PDF and the answer in single view.

If you selected a problem on a single page, A shows that page. If you had two pages open, A shows the page opposite the side where you released your finger or mouse, even when the selection spans both pages. Browsing in A leaves the original PDF view and the AI's PDF access permissions unchanged.

Select part of a grading result to open the question sheet (B) full screen. Use the split button to scroll through the result in A while writing your question in B. If you select part of the teacher's reply to ask another question, A shows that reply.

Use the thumbnails at the top left to switch between the PDF, answer sheet, grading results and follow-ups. A green outline marks the current screen. To resume an answer from the PDF, select the green ▶ on the marked area of the original page.

1. From the worksheet's settings, open **Text index** and choose **Create index**. Indexing sends embedded PDF text to the AI and stores the text and index in your browser's `TutoTutoBookIndexDB`. You can pause and resume indexing. Images are not transcribed.
2. Open the worksheet and enable text access under **PDF access**. Access starts off and expires when you close the worksheet. The last page in the selection sets the default limit. You can allow later pages and page images separately.
3. During grading or a follow-up, the AI can search for missing information or request specific pages of text. Direct page requests work without an index. With your permission, the AI can then request an entire PDF page as an image, excluding notes and answers added in the app. Select a page number in the result to open that page.

Each successful grading or follow-up counts once, even when the AI requests additional material.

## Repository structure

This repository pins its dependencies as Git submodules and manages the frontend build and deployment.

| Location | Role |
|---|---|
| `repos/tutotuto-app` | TutoTuto frontend |
| `repos/home-teacher-api` | Express API shared by TutoTuto and DoriDori |
| `repos/home-teacher-common` | Shared UI, PDF display, storage, and authentication |
| `repos/drawing-common` | Drawing infrastructure |

The API source and deployment are maintained in the separate [home-teacher-api](https://github.com/ThousandsOfTies/home-teacher-api) repository.
DoriDori's text indexing and reading features and CopiCopi's drawing evaluation are maintained in their respective apps.

## Local development

Use Node.js 20, matching the frontend CI, along with npm and Git. The Make commands require GNU Make and a Unix-like shell.

```bash
git clone --recurse-submodules https://github.com/ThousandsOfTies/TutoTuto.git
cd TutoTuto
make setup
```

Set `VITE_FIREBASE_*` and `VITE_API_URL=http://localhost:3003` in `repos/tutotuto-app/.env.local`.
Create `repos/home-teacher-api/.env` using the API's [example configuration](https://github.com/ThousandsOfTies/home-teacher-api/blob/main/.env.example). Keep API keys on the server. Do not append `/api` to the API base URL.

Start the frontend and API in separate terminals:

```bash
make dev         # Frontend: http://localhost:3000
make dev-server  # Shared API: http://localhost:3003
```

Without Make, run `npm install` in the drawing, shared UI, and app submodules, run `npm ci` in the API submodule, and run `npm run build` in the drawing submodule.
Then run `npm run dev:all` in the app submodule to start both services. When started through the app, the API also reads the legacy app `server/.env` for compatibility. If PowerShell blocks `npm.ps1`, use `npm.cmd`.

Run `make build` to build the frontend. In the app submodule, use `npm run typecheck` and `npm test`, followed by `npm run test:bundle` after a build. Run the API's `npm test` in the API submodule.

## Updates and deployment

Commit and push changes to each affected submodule before updating its gitlink in this repository. See [AGENTS.md (Japanese)](AGENTS.md) for the workflow and translation rules.
`make init` restores pinned commits; `make update` advances submodules to their configured tracking branches. To validate a new submodule commit before updating its gitlink, run checks directly in that submodule.

Pushing to this repository's `main` branch deploys the frontend to GitHub Pages. The shared Cloud Run API is deployed separately from the API repository.
The pinned submodule commits and the production API version are managed separately. See the [frontend deployment guide (Japanese)](.agent/workflows/deployment.md) and [API deployment guide](https://github.com/ThousandsOfTies/home-teacher-api/blob/main/DEPLOYMENT.md).
