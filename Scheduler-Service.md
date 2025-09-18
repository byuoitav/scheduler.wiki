Service Overview

* **What it is**
  A small service + web UI used on room “scheduling touch panels.” It talks to calendar systems to show a room’s availability and let people book/reserve right from the screen. The repo description says: “The UI and service for the scheduling touchpanels.” ([[GitHub](https://github.com/byuoitav/scheduler)][1])

* **What’s inside (at 10,000 ft)**

  * **Backend (Go):** a server plus packages under `calendars/*` and `handlers/*`. The calendar adapters include **Google (G Suite)**, **Microsoft Exchange**, and **Teamup**, implying the service can read/create events against multiple backends. These submodules are published on pkg.go.dev (so they’re importable, versioned). ([[Go Packages](https://pkg.go.dev/github.com/byuoitav/scheduler)][2])
  * **Frontend (TypeScript/HTML/CSS):** a `web/` directory provides the touch-panel UI that runs on the device and talks to the Go service. (The repo language breakdown lists TypeScript, HTML, SCSS.) ([[GitHub](https://github.com/byuoitav/scheduler)][1])
  * **Ops bits:** `Dockerfile`, `makefile`, and tagged releases show it’s meant to be built and deployed as a compact service (often to an appliance/PI or container). ([[GitHub](https://github.com/byuoitav/scheduler)][1])

* **How it fits together (conceptually)**

  1. The **panel UI** loads in a kiosk-style browser and calls the **Go HTTP API**.
  2. The **API** routes requests to a **calendar adapter** (`gsuite`, `exchange`, or `teamup`) to fetch availability, post new reservations, etc.
  3. The panel shows “Available/Busy,” upcoming meetings, and simple booking actions.

* **Who uses/maintains it**
  It’s from **BYU OIT AV Services**. An earlier UI repo (`av-scheduling-ui`) was marked archived and points here as the maintained version, which lines up with this code being the “current” one they reference. ([[GitHub](https://github.com/byu-oit/av-scheduling-ui?utm_source=chatgpt.com)][3])

* **Maturity / recency snapshot**
  The Go module has tagged versions (e.g., `v0.3.4`), and the calendar subpackages were republished on pkg.go.dev in Oct 2024; the main repo lists releases through Nov 2020. So it’s established, with later tweaks to the calendar adapters. ([[Go Packages](https://pkg.go.dev/github.com/byuoitav/scheduler)][2])

If you want, I can zoom in next on either the API surface (endpoints, auth, env vars) or the UI flows (what screens/actions exist) and sketch a quick diagram.

[1]: https://github.com/byuoitav/scheduler "GitHub - byuoitav/scheduler: The UI and service for the scheduling touchpanels"
[2]: https://pkg.go.dev/github.com/byuoitav/scheduler "scheduler command - github.com/byuoitav/scheduler - Go Packages"
[3]: https://github.com/byu-oit/av-scheduling-ui?utm_source=chatgpt.com "GitHub - byu-oit/av-scheduling-ui: Scheduling Device Interface"