# Voca — India Edition

[Open live demo](https://voca-interviews-ks28.nuttydance1024.chatgpt.site) · The public demo uses rule-based practice feedback and does not require an AI API key.

Voca is an interview practice and recruiter review platform built with React, TypeScript, Tailwind, shadcn/ui-style Radix components, Framer Motion, Monaco, Recharts, Express and PostgreSQL. Use Node.js 24 with npm. Run commands in the extracted project directory.

## Highlights

- Animated 3D ribbon background, glass navigation and sticky Practice Now / Watch Demo buttons.
- 31 preset interview roles, searchable role selection and a custom role field.
- Guided interview practice, aptitude and coding exercises, and feedback reports.

## India edition

- Choose a campus placement, off-campus fresher or experienced hiring track in candidate setup and recruiter templates. Set a location or choose Remote (India). The optional CTC field refers to the advertised package in lakh rupees per annum. A value of 7.5 displays ₹7,50,000 annually. This is not an estimate of take-home pay. The example package and sample employer names are illustrative.
- Practice questions cover project ownership, internships, notice periods, handovers, UPI retries and fixed versus variable pay. A recruiter can copy an invitation message including the role, location and package for WhatsApp or email. The app never sends it automatically. Anyone with an invitation link and a candidate login can see that template.
- Try the independent Aptitude round. Each topic has five questions with worked solutions, and the mixed set randomly selects three from each topic. Practice is untimed and does not affect recruiter reports.
- Dictation options include Indian English, Hindi, Tamil, Telugu, Kannada, Malayalam, Marathi and Bengali. Pick the language before activating the mic. Actual language availability is browser-dependent. Questions, reports and the interface remain in English. Local practice scoring and resume keyword matching are English-oriented. Review transcripts manually before submission.
- Dates, streaks and daily analytics follow Asia/Kolkata, even on a device set to a different time zone. The database keeps absolute timestamps. Existing templates and interview records remain readable without a schema change. Existing demo sessions retain their names and questions. A fresh profile loads the India examples.
- The beta displays ₹0. No payment collection or invoicing is enabled.

## Quick demo

```sh
npm ci
npm run dev:demo
```

Open [localhost:5173](http://localhost:5173). Choose **Practice Now** and **Start as candidate**. In Interview Setup, choose or search a Target Role, then select **Apply role** if you changed it. Use **Sign in** to explore the seeded dashboards. Sign out from the sidebar to switch roles. The demo does not require a server, accounts or an API key. It stores sample data and responses in localStorage, so anyone with access to the browser profile can read or change them. Use fictional information. **Reset demo data** restores the initial examples. Demo invitations work only in the same browser profile and origin.

## Full app with PostgreSQL

Install Docker with Compose for the local database, or use an existing PostgreSQL instance. For a fresh checkout run the following commands. Skip npm ci if already installed.

```sh
npm ci
npm run init:local
docker compose up -d --wait db
npm run db:setup
npm run dev:full
```

Open [localhost:5173](http://localhost:5173). The Vite process proxies /api to Express on 127.0.0.1 port 4000. Use the exact origin in APP_ORIGIN. If a port is in use, stop the conflicting process or update the dev proxy, launch scripts and environment together. Stop the app with Ctrl+C. The command `docker compose stop db` stops PostgreSQL while preserving the volume.

- The initializer creates a private development .env file without overwriting existing settings. With an existing database, edit DATABASE_URL before db:setup and omit the Compose command.
- The setup command applies server/schema.sql and optionally seeds sample records in one transaction. With SEED_PASSWORD configured, use alex@voca.example for a candidate, riya@voca.example for a recruiter or sam@voca.example for an administrator. The generated password is in .env. The existing demo login addresses are preserved. The new display names are Arjun Nair, Riya Patel, Meera Rao, Kavya Iyer and Aman Singh. Remove SEED_PASSWORD before database setup for a clean installation.
- For a dedicated administrator, set ADMIN_EMAIL and a unique ADMIN_PASSWORD of at least 16 characters before setup. Use an unused address. Re-running setup does not reset passwords or elevate existing users. Clear the bootstrap password after creation.
- Email registration supports candidates and recruiters. Public registration never creates an admin. Sign-out invalidates all JWTs for the account. Suspending a user revokes active sessions.

## AI and sign-in

Set ANTHROPIC_API_KEY in the server environment, and choose an available Claude model with CLAUDE_MODEL. Restart Express. The workspace shows Claude when a key is configured. The server uses the [Anthropic Messages API](https://platform.claude.com/docs/en/api/messages). Browser code never receives the key.

Each new interview generates 8, 9 or 10 questions. A Claude session makes one model request to create the initial list and one per submission. Adaptive follow-ups can replace the next question, keeping the total fixed. The input includes the selected role, difficulty, type and optional resume text. Each evaluation includes the question, submitted text and up to two prior turns. The rubric validates five integer scores from 1 to 10, a strength, feedback, a tip, an improved sample and an optional follow-up. Skips score 1. Invalid responses or timeouts return an error so the candidate can retry. The server never silently replaces a failed Claude review with a practice estimate. Development without an API key uses the practice bank and simple language heuristics. Start a new session after changing engines.

For Google login, register a Web OAuth client and set GOOGLE_CLIENT_ID and GOOGLE_CLIENT_SECRET. Add the exact redirect URI `http://localhost:5173/api/auth/google/callback` or the deployed APP_ORIGIN plus `/api/auth/google/callback`. See [Google OpenID Connect](https://developers.google.com/identity/openid-connect/openid-connect). The callback validates state, nonce, PKCE and the Google ID token. A matching email on an existing password account is never silently linked. Use the original sign-in method.

## Using the app

1. Select a role, interview type, difficulty and length. Paste a resume or upload a text PDF or TXT file up to 4 MB. PDF extraction supports up to 12 pages. Check the extracted text. The app sends up to 16,000 characters for question generation and does not store the original file.
2. Read the consent notice before entering. Camera and microphone start off. The local video preview uses WebRTC media capture via getUserMedia. No remote video call or media recording is made. Web Speech defaults to Indian English and uses an Indian English voice where available. Browser support and permissions vary. Speech recognition may send audio to the browser provider. Type or edit answers if voice is unavailable. For physical devices use HTTPS or localhost.
3. Pause to stop devices and the timer. Resume from history after leaving. Only submitted answers and the elapsed time at submission persist. Scores are averages over the five dimensions. Confidence uses wording only. Filler counts are estimates. Bookmark responses from the report.
4. Resume analysis runs locally. It weights job-description keyword overlap at 70% and section, action verb and metric checks at 30%. The estimate cannot predict how a particular employer will screen a resume.
5. The coding round provides JavaScript, Java and Python editing. Review is static. No untrusted code runs. Use Ctrl+M for keyboard Tab navigation. Editor drafts last while the page stays mounted.
6. Recruiters create templates and copy invitation links. Anyone with a link and a candidate account can submit. The server enforces template settings and limits report access to the candidate and, once complete, the template owner. Open a report and select **Export PDF**, then **Save as PDF** in the browser. Rankings show attempts, including repeated attempts. Filter by template before comparing results. Coaching scores require human review and should never decide hiring.
7. Admins see aggregate counts and can suspend or restore non-admin users. The admin API does not return interview transcripts.

## Build and deploy

```sh
npm test
npm run build:server
npm start
```

Express serves the built client and API on PORT. To test this build directly, stop Vite and set APP_ORIGIN to http://localhost:4000 before starting Express. Adjust the Google redirect URI accordingly. For the static preview alone, run `npm run build:demo`. The default build selects the server when VITE_BACKEND=server.

For an internet deployment, set NODE_ENV=production, use an HTTPS APP_ORIGIN without a trailing slash, and supply a valid Anthropic key. Production startup refuses HTTP or a missing AI key. Use a TLS reverse proxy, configure TRUST_PROXY_HOPS only for a known proxy topology, and restrict direct access to Express. Provision a separate database and application secrets. Never use seed accounts in production. For a new installation generate two independent values by running the following command twice, using one for JWT_SECRET and the other for DATA_KEY.

```sh
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

JWTs expire after eight hours in HTTP-only, same-site cookies. HTTPS enables the secure cookie flag. The API checks POST origin, validates input with Zod and limits requests by IP and authenticated AI usage. Passwords use salted scrypt. AES-256-GCM encrypts the interview payload with record ID binding. Account names, email, roles, template settings, ownership and timestamps remain queryable. Use database and backup encryption, managed keys and TLS for remote PostgreSQL. Losing DATA_KEY makes historical interviews unreadable. Plan a re-encryption migration before rotating it.

### Launch checklist

- Run real-provider tests for Google, microphone and Claude in your target browsers. Validate content quality and fairness for each role with a human reviewer. The practice fallback cannot judge factual correctness.
- Set email verification, recovery and recruiter enrollment policies before opening registration. Add delivery and recovery flows if required. Current email accounts use passwords without address verification.
- Define retention and deletion policies for transcripts, review service-provider data handling and establish invitation expiry rules. Template links are reusable and currently have no expiry.
- Use a shared limiter for multiple server instances. The in-memory limits are per process. Add paginated history for large deployments, monitoring and backup restore tests.
- Replace illustrative testimonials, beta pricing and example employer references with approved content before a public marketing launch.

## API map

The client uses hash routing for links and same-origin JSON requests for the API. POST routes require the configured Origin and application/json. Successful authentication sets the session cookie. Errors use a JSON error field.

| Method | Route | Purpose |
| --- | --- | --- |
| GET | /api/auth/me | Current user and available integrations |
| POST | /api/auth/register, /api/auth/login, /api/auth/logout | Manage sessions |
| GET | /api/auth/google, /api/auth/google/callback | Google authorization flow |
| GET | /api/dashboard | Role-scoped data and aggregates |
| POST | /api/templates | Recruiter template settings |
| GET | /api/templates/:id | Look up a shared template |
| POST | /api/sessions | Start from settings, consent and optional template |
| GET | /api/sessions/:id | Resume or read a report |
| POST | /api/sessions/:id/answer | Submit index, text, skip and seconds |
| POST | /api/sessions/:id/save | Bookmark by index and saved flag |
| POST | /api/code | Review language, challenge index and source |
| POST | /api/users/:id | Admin sets disabled flag |

## Source and tests

- src contains screens, browser media, local preview persistence, component styles and UI primitives.
- server contains Express routes, OAuth, encryption, the Claude adapter, PostgreSQL setup and schema.
- shared contains request and response schemas, analytics helpers, sample data and the offline question bank.
- tests/api.test.ts uses Supertest with PGlite, an embedded PostgreSQL build. Tests cover authentication, isolation, template enforcement, answer order, scoring, bookmarks, encryption, suspension and a mocked Claude response contract. They do not require provider credentials.
