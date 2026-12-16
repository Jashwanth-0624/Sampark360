# SAMPARK 360 — PM-AJAY Portal

**SAMPARK 360** is a React and Vite web portal built for managing **PM-AJAY** (*Pradhan Mantri Anusuchit Jaati Abhyuday Yojana*) infrastructure and welfare projects across Indian States and Union Territories. It brings together project tracking, implementing/executing agency directories, fund release ledgers, multi-level approval queues, Kanban task boards, geo-tagged photo evidence, stakeholder communications, and visual analytics in a single unified interface.

> **Note on Current Implementation:** All entity operations (`Project`, `Agency`, `FundTransaction`, `Task`, `Approval`, `State`, `District`, `PhotoEvidence`, `User`) currently run against client-side in-memory stores (`Entities/all.js`, `Entities/Agency.js`, `Entities/index.js`), and file upload/extraction helpers (`integrations/Core.js`) are placeholder stubs. Changes made in the UI persist only for the current browser session until reloaded.

---

## Key Features

- **Executive & SAMPARK Dashboards (`/dashboard`, `/sampark`)**: Displays key metrics (total/active/completed/delayed projects, total allocated budget, funds released, pending approvals), PM-AJAY component progress (`Adarsh Gram`, `GIA`, `Hostel`), recent projects, and quick-navigation actions.
- **Agency Registry (`/agency-registry`)**: Searchable directory of `Implementing` and `Executing` agencies with contact details, status badges, CSV export, and an **Add New Agency** modal with State/District selection (`Components/agency/AddAgencyDialog.jsx`).
- **Interactive Projects Map (`/projects-map`)**: Interactive Leaflet map centered on India (`[20.5937, 78.9629]`) using OpenStreetMap tiles to plot projects with GPS coordinates, status badges, location info, and progress bars.
- **Projects List & Creation (`/projects-list`)**: Searchable table of projects with multi-criteria filtering (`Component`, `Status`, `State`, `Priority`) and a **Create Project** modal (`Components/project/CreateProjectDialog.jsx`).
- **Fund Flow Ledger (`/fund-flow`)**: Transaction history table tracking releases, approvals, adjustments, and refunds, paired with a **Schedule Release** dialog (`Components/fund/ScheduleReleaseDialog.jsx`) to record new fund releases.
- **Approvals Workflow (`/approvals`)**: Tabbed approval queue (`Pending`, `Approved`, `Rejected`) displaying SLA deadlines and confirmation modals with optional reviewer comments.
- **Work Allocation Board (`/task-board`)**: Four-column drag-and-drop Kanban board (`To Do`, `In Progress`, `Review`, `Completed`) built with `@hello-pangea/dnd`, displaying priority badges, due dates, overdue indicators, and assignees.
- **Geo-Tagged Evidence Gallery (`/evidence-gallery`)**: Tabbed gallery (`All`, `Pending`, `Verified`, `Flagged`) with hover metadata cards and an **Upload Evidence** form supporting browser geolocation capture (`navigator.geolocation`).
- **Communication Hub (`/communications`)**: Pinned announcements, project discussion threads, official announcements, and a **New Broadcast** dialog targeting States, Agencies, District Officers, or Admins.
- **Reports & Analytics (`/reports`)**: Four-tab analytics suite (`Overview`, `Financial`, `Performance`, `Trends`) built with Recharts, automated insight cards, and one-click full dashboard JSON export.
- **Admin Console (`/admin-console`)**: Admin-only view (`role === "admin"`) providing one-click CSV exports for Projects, Agencies, Fund Transactions, Tasks, Approvals, and Photo Evidence, along with UI panels for User Management, Audit Logs, Demo Data seeding, Judge Evaluation Pack, System Health, and an Acceptance Criteria checklist.
- **Global Shell (`Layout.jsx`)**: Responsive sidebar with role-based navigation and pending approval count badge, debounced global search across pages and projects, notifications drawer, and language switcher (`English`, `हिंदी`, `தமிழ்` via `Components/LanguageContext.jsx`).
- **Help & Training (`/help`)**: FAQ accordion and support contact (`support@pm-ajay.gov.in`), complemented by `public/user-guide.md`.

---

## Tech Stack & Architecture

| Layer | Technology |
| --- | --- |
| **UI Framework** | React `^18.3.1`, React DOM `^18.3.1` |
| **Routing** | React Router DOM `^6.26.2` (`BrowserRouter`) |
| **Build Tool** | Vite `^7.1.10` with `@vitejs/plugin-react` `^4.3.1` |
| **Styling** | Tailwind CSS `^3.4.13`, PostCSS `^8.4.49`, Autoprefixer `^10.4.20` |
| **UI Components & Icons** | Custom React + Tailwind primitives (`Components/ui/*`), `lucide-react` `^0.460.0` |
| **Mapping** | `leaflet` `^1.9.4`, `react-leaflet` `^4.2.1` (OpenStreetMap tiles & unpkg Leaflet assets) |
| **Charts & Data Viz** | `recharts` `^2.12.7` (Bar, Pie, Line, Area, Radar charts) |
| **Drag & Drop** | `@hello-pangea/dnd` `^16.6.0` |
| **Date Formatting** | `date-fns` `^3.6.0` |

### Architecture Overview

1. **Entry & Routing (`src/main.jsx`, `src/App.jsx`, `Layout.jsx`)**: `src/main.jsx` mounts `<App />` inside `<BrowserRouter>`. `App.jsx` wraps all routes inside the shared `<Layout />` shell, which provides the sidebar, header search bar, language context (`LanguageProvider`), notification sheet, and role-based visibility (`admin` vs `user`).
2. **Pages & Feature Dialogs (`Pages/`, `Components/`)**: Each route maps to a page component in `Pages/`. Creation workflows (`AddAgencyDialog`, `CreateProjectDialog`, `ScheduleReleaseDialog`) live in feature subfolders under `Components/` and use shared primitives from `Components/ui/`.
3. **Entity Layer & Schemas (`Entities/`)**: Data access is abstracted through entity modules (`Entities/index.js`, `Entities/all.js`, `Entities/Agency.js`, and per-entity re-export files). JSON Schema files (`Entities/*.json`) define the full data contracts for `Project`, `Agency`, `FundTransaction` (`FundTranasaction.json`), `Approval`, `Task`, `PhotoEvidence`, `AuditLog`, `Document`, `State`, and `District`.
4. **Path Aliasing**: `@/*` resolves to the project root in both `vite.config.js` and `jsconfig.json`.

---

## Directory Structure

```text
Sampark/
├── index.html                          # HTML entry point
├── package.json                        # Scripts and npm dependencies
├── vite.config.js                      # Vite configuration and '@' path alias
├── tailwind.config.js                  # Tailwind CSS content paths and theme
├── postcss.config.js                   # PostCSS plugins (tailwindcss, autoprefixer)
├── jsconfig.json                       # Editor path alias configuration
├── vercel.json                         # Vercel static build and SPA rewrite config
├── ecosystem.config.cjs                # PM2 dev server configuration (CommonJS)
├── ecosystem.config.js                 # PM2 dev server configuration
├── Layout.jsx                          # Main app shell (sidebar, header, search, notifications)
├── src/
│   ├── main.jsx                        # React root mount with BrowserRouter
│   ├── App.jsx                         # Route definitions
│   └── index.css                       # Tailwind directives & Leaflet CSS/marker styles
├── Pages/
│   ├── Dashboard.jsx                   # Primary overview dashboard (/dashboard)
│   ├── SamparkDashboard.jsx            # Standalone SAMPARK dashboard layout (/sampark)
│   ├── AgencyRegistryLocal.jsx         # Active in-memory Agency Registry (/agency-registry)
│   ├── AgencyRegistry.jsx              # Alternative Agency Registry component
│   ├── AgencyRegistryEmbed.jsx         # Iframe embed pointing to external Base44 app
│   ├── ProjectsMap.jsx                 # Leaflet interactive map (/projects-map)
│   ├── ProjectsList.jsx                # Filterable projects table (/projects-list)
│   ├── FundFlow.jsx                    # Fund transactions ledger (/fund-flow)
│   ├── Approvals.jsx                   # Pending/Approved/Rejected workflow (/approvals)
│   ├── TaskBoard.jsx                   # Drag-and-drop Kanban board (/task-board)
│   ├── EvidenceGallery.jsx             # Geo-tagged photo evidence gallery (/evidence-gallery)
│   ├── Communications.jsx              # Announcements and message threads (/communications)
│   ├── Reports.jsx                     # Multi-tab Recharts analytics & JSON export (/reports)
│   ├── Help.jsx                        # FAQ and support page (/help)
│   └── AdminConsole.jsx                # Admin exports, checklists, and tools (/admin-console)
├── Components/
│   ├── LanguageContext.jsx             # Language state and translation lookup hook
│   ├── ProfileSettingsDialog.jsx       # Profile settings modal component
│   ├── agency/
│   │   └── AddAgencyDialog.jsx         # Register new agency modal
│   ├── fund/
│   │   └── ScheduleReleaseDialog.jsx   # Schedule fund release modal
│   ├── project/
│   │   └── CreateProjectDialog.jsx     # Create new project modal
│   └── ui/                             # Reusable UI primitives (accordion, alert, avatar, badge,
│                                       # button, card, dialog, dropdown-menu, hover-card, input,
│                                       # label, popover, progress, select, sheet, sidebar,
│                                       # skeleton, table, tabs, textarea)
├── Entities/
│   ├── index.js                        # Mock User service & entity barrel exports
│   ├── all.js                          # In-memory datasets & CRUD methods for all entities
│   ├── Agency.js                       # Standalone in-memory Agency store
│   ├── Approval.js / FundTransaction.js / PhotoEvidence.js / Project.js / Task.js / User.js
│   └── *.json                          # JSON Schemas (Agency, Approval, AuditLog, District,
│                                       # Document, FundTranasaction, PhotoEvidence, Project,
│                                       # State, Task)
├── integrations/
│   └── Core.js                         # Stubs for ExtractDataFromUploadedFile and UploadFile
├── utils/
│   └── index.js                        # createPageUrl helper (PascalCase -> kebab-case route)
└── public/
    ├── user-guide.md                   # Quick-start user guide
    └── data/
        └── fund_flow.json              # Sample fund flow JSON data
```

---

## Prerequisites

- **Node.js** and **npm** (required for Vite `^7.1.10` and React `^18.3.1`)
- **Git** (to clone the repository)
- **Internet access** in the browser when viewing `/projects-map` (for OpenStreetMap tiles and Leaflet CSS/marker assets loaded from `unpkg.com/leaflet@1.9.4`)

---

## Installation & Setup

1. **Clone the repository:**

   ```bash
   git clone git@github.com:eng24ds0018-git/sampark360.git
   cd sampark360
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Environment variables:**

   No `.env` or `.env.example` files exist in this repository, and the frontend source code does not read any `import.meta.env` or `process.env` variables. No external API keys or database connections are required to run the application locally.

---

## Usage & Examples

### Running in Development Mode

Start the Vite development server (`server.host: true` is configured in `vite.config.js`):

```bash
npm run dev
```

By default, Vite serves the app at `http://localhost:5173`.

### Building & Previewing Production Bundle

Build the static assets into `dist/` (with sourcemaps enabled in `vite.config.js`):

```bash
npm run build
```

Preview the production build locally across the network (`vite preview --host`):

```bash
npm run preview
```

### Application Routes

All routes are defined in `src/App.jsx`:

| Route | Component | Description |
| --- | --- | --- |
| `/` | `Navigate` | Redirects to `/dashboard` |
| `/dashboard` | `Pages/Dashboard.jsx` | Main overview dashboard |
| `/sampark` | `Pages/SamparkDashboard.jsx` | Alternative SAMPARK dashboard layout |
| `/agency-registry` | `Pages/AgencyRegistryLocal.jsx` | Implementing & executing agency directory |
| `/projects-map` | `Pages/ProjectsMap.jsx` | Interactive Leaflet project map |
| `/projects-list` | `Pages/ProjectsList.jsx` | Filterable projects table & creation dialog |
| `/fund-flow` | `Pages/FundFlow.jsx` | Fund release ledger & scheduling dialog |
| `/approvals` | `Pages/Approvals.jsx` | Pending, approved, and rejected workflow tabs |
| `/task-board` | `Pages/TaskBoard.jsx` | Drag-and-drop Kanban task board |
| `/evidence-gallery` | `Pages/EvidenceGallery.jsx` | Geo-tagged photo evidence gallery |
| `/communications` | `Pages/Communications.jsx` | Announcements, threads, and broadcast dialog |
| `/reports` | `Pages/Reports.jsx` | Recharts analytics and JSON export |
| `/help` | `Pages/Help.jsx` | FAQs and support information |
| `/admin-console` | `Pages/AdminConsole.jsx` | Admin exports, health, logs, and checklist (visible to `admin` role) |

### Default Mock User

`Entities/index.js` returns a default authenticated user (`User.me()`) with the `admin` role so all navigation items—including **Admin Console**—are accessible out of the box:

```js
{
  full_name: 'Admin User',
  email: 'admin@example.com',
  role: 'admin',
  agency_name: 'Sample Agency',
  state_name: 'Sample State'
}
```

---

## Deployment

### Vercel (Static Build)

`vercel.json` is configured for Vercel static builds using `@vercel/static-build`, outputting `dist` and rewriting all routes to `/index.html` for client-side React Router navigation:

```json
{
  "version": 2,
  "builds": [
    {
      "src": "package.json",
      "use": "@vercel/static-build",
      "config": { "distDir": "dist" }
    }
  ],
  "routes": [
    { "handle": "filesystem" },
    { "src": "/.*", "dest": "/index.html" }
  ]
}
```

Deploy using the Vercel CLI:

```bash
vercel --prod
```

### PM2 (Local Windows Dev Daemon)

`ecosystem.config.cjs` and `ecosystem.config.js` define a PM2 process named `sampark` running `npm run dev -- --host 127.0.0.1 --port 5173 --strictPort` via `cmd.exe /c` with `NODE_ENV=development`.

> **Note:** Both files specify `cwd: "C:/Users/manmi/OneDrive/Desktop/Sampark"`. Update `cwd` to your local repository path before starting with PM2:

```bash
pm2 start ecosystem.config.cjs
```

---

## Contributing & License

### Contributing

1. Fork the repository and create a feature branch (`git checkout -b feature/your-feature`).
2. Make your changes and verify the production build completes without errors (`npm run build`).
3. Commit your changes and open a pull request describing what changed and why.

### License

No `LICENSE` file or `license` field in `package.json` is currently specified in this repository.
