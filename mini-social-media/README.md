# JourneySpace: Mini Social Media Platform (frontend prototype)

## Start
Open `index.html` in a browser, or use VS Code Live Server. No installation required.

## Demo accounts
- User: `alex@example.test` / `demo123`
- Admin: `admin@example.test` / `admin123`
- Or create a fictional demo account.

## Features
Registration, login, interest selection, feed, explore/search, journeys (create, toggle public/private, delete), text posts with media placeholders, likes, comments, profile edit, invitations, and basic admin moderation. Responsive mobile layout.

## Modules
- A: Journey management
- B: Publication management. Every publication belongs to a journey. Deleting a journey also deletes its publications in demo mode.
- Roles: user and administrator.

## Important: NOT production-ready
This is **frontend-only**. All data (including demo passwords) is stored in browser localStorage. Session selection uses sessionStorage. These are **not secure authentication or authorization**. Do not enter real passwords or personal information. The backend team must implement PHP/MySQL persistence, server-side authorization, password hashing, secure sessions, CSRF protections, input validation, file uploads, API error handling, and later distributed services/JWT as required by the professor.

`js/api.js` is the integration starting point. Replace the demo state operations in `js/app.js` with calls to agreed PHP endpoints. Do not trust user IDs or roles supplied by the browser.

Suggested endpoints: POST `/api/register.php`, POST `/api/login.php`, POST `/api/logout.php`, GET `/api/me.php`, GET/POST `/api/journeys.php`, PATCH/DELETE `/api/journey.php?id=`, GET/POST `/api/posts.php`, DELETE `/api/post.php?id=`, POST `/api/likes.php`, POST `/api/comments.php`, POST `/api/invitations.php`.

## Professor deliverables
This is only the HTML/CSS/JS contribution, not the complete three-phase security/deployment project. Add the AI prompt to your team's `prompts/` directory, identifying Microsoft 365 Copilot (GPT-6 reasoning model), as required by the assignment.
