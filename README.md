# Campus Spatial AI

A next-generation, AI-powered centralized platform for smart campus management. Students and faculty can seamlessly request services, report facility issues, and track tickets through an immersive 3D spatial interface powered by an Agentic AI bridge.

![Campus Spatial AI — 3D Map & Bento Dashboard](docs/screenshots/campus-spatial-ai-overview.jpg)

---

## 🚀 Features

- **Immersive 3D Campus Map:** Visualize real-time support tickets physically mapped onto an interactive 3D twin of your campus using **Three.js** and **React Three Fiber**, with smooth camera fly-to animations (`CameraControls`) and OLED-dark styling.
- **Agentic AI Interface:** Powered by **Google Gemini**, the `"Ask Spatial AI..."` command bar translates natural language (e.g., *"There's a broken chair in the library"* or *"The AC in Lab 3 is leaking"*) into structured support tickets and flies the 3D camera directly to the corresponding building.
- **Auto-Categorization & Triage:** The AI agent automatically infers the **intent**, **department**, **priority** (`Urgent`, `High`, `Medium`, `Low`), and **campus location** (`ADMIN_BLOCK`, `LAB_3`, `LIBRARY`, `CAFETARIA`, `MAIN_GATE`, `HOSTEL_A`) without manual form filling.
- **Real-Time Supabase Sync:** Tickets sync via **Supabase (PostgreSQL)** and poll every 3 seconds so the 3D map markers and dashboard stay up to date without page refreshes (with `fallbackData.json` resilience if offline).
- **Role-Based Views:** Switch seamlessly between **Admin / Faculty** (system-wide triage & management) and **Student** (personal ticket history) from the top-right role selector.
- **Admin Management Dashboard:** Filter tickets by priority, search by title/description, track live **Active**, **Resolved**, and **Avg Time** metrics, and update ticket statuses inline. Marking a ticket as **Completed** / **Resolved** clears it from the active 3D map view.
- **Apple-Style Dark Mode UI:** Built with **Framer Motion**, **Tailwind CSS**, and glassmorphic `backdrop-blur` Bento cards for a fluid, responsive experience, plus a collapsible dashboard panel for unobstructed 3D navigation.

---

## 🛠️ Tech Stack

- **Frontend:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, Framer Motion
- **3D Rendering:** Three.js, React Three Fiber (`@react-three/fiber`), React Three Drei (`@react-three/drei`)
- **Backend & Database:** Next.js Route Handlers (`/api/agent`, `/api/requests`, `/api/requests/[id]`), Supabase (PostgreSQL)
- **AI Integration:** Google Gen AI SDK (`@google/genai`) using `gemini-3.1-pro-preview` & `gemini-2.5-flash` with intelligent heuristic fallback

---

## 📁 Project Structure

```text
├── docs/
│   └── screenshots/
│       └── campus-spatial-ai-overview.jpg   # Portfolio & README screenshot
├── public/
│   ├── fallbackData.json                    # Offline fallback ticket dataset
│   └── srinivas.glb / *.glb                 # 3D campus model assets
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── agent/route.ts               # Gemini Agentic AI router
│   │   │   └── requests/                    # Ticket CRUD endpoints
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx                         # Main 3D spatial workspace
│   ├── components/
│   │   ├── AgenticInterface.tsx             # Floating AI search & triage bar
│   │   ├── CampusMap.tsx                    # 3D R3F canvas, buildings & markers
│   │   ├── DashboardBento.tsx               # Stats, request form & ticket feed
│   │   ├── IntroSplash.tsx                  # Animated startup splash screen
│   │   ├── RequestForm.tsx                  # Manual issue submission card
│   │   └── TicketCard.tsx                   # Ticket item with status controls
│   └── lib/
│       ├── constants.ts                     # 3D coordinates for campus zones
│       └── supabase.ts                      # Supabase client setup
├── supabase-schema.sql                      # Database table schema
└── package.json
```

---

## 🏃‍♂️ Getting Started

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd campus-spatial-ai
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   Create a `.env` file in the root directory:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   GEMINI_API_KEY=your_gemini_api_key
   ```

4. **Set up the database (optional for local fallback):**
   Run the SQL in `supabase-schema.sql` in your Supabase SQL Editor, and optionally seed sample data using `seed.js`.

5. **Run the development server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 💡 Use Case & Impact

Traditionally, reporting campus issues (such as a water leak, Wi-Fi outage, or broken lab equipment) requires navigating clunky portals, manually picking categories, and hoping the ticket reaches the right department.

**Campus Spatial AI** replaces that friction with a single natural-language prompt. A student describes what is wrong, the AI agent triages the priority and department, places a 3D marker directly on the campus twin, and surfaces it on the facility manager's live Bento dashboard—making issue clusters immediately visible and actionable.
