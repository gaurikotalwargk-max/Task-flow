# Quick Drop

Real-time cross-device text sharing. One account, one private workspace, every
device you sign in on. Text, links, notes and code dropped on a laptop appear on
the phone and the tablet a moment later.

* Backend: C++ with [Crow](https://crowcpp.org) · Database: MySQL 8 · Real-time: WebSockets
* Frontend: plain HTML / CSS / JavaScript
* Phases: see [ARCHITECTURE.md](ARCHITECTURE.md) — **this repository is at Phase 1**

---

## 1. What Phase 1 delivers

| Piece | File |
| --- | --- |
| Database schema (all phases) | `database/schema.sql` |
| Server entry point | `server/main.cpp` |
| Configuration loader | `server/config.*` |
| MySQL connection pool | `server/db.*` |
| Static file server (path-traversal safe) | `server/static_files.*` |
| API: `GET /api/health` | `server/routes.*` |
| Design system | `public/css/quickdrop.css` |
| Landing page | `public/index.html` + `public/css/landing.css` + `public/js/landing.js` |
| Sign in / sign up pages (forms already wired to the future API) | `public/login.html`, `public/signup.html`, `public/js/auth.js` |
| UI preview server (optional, no C++ needed) | `scripts/dev-server.js` |

---

## 2. Install the toolchain (once, Windows)

| Tool | Command / link |
| --- | --- |
| Visual Studio 2022 (or Build Tools) with **Desktop development with C++** | <https://visualstudio.microsoft.com/downloads/> |
| CMake ≥ 3.21 | comes with Visual Studio, or `winget install Kitware.CMake` |
| Git | `winget install Git.Git` |
| vcpkg | see below |
| MySQL 8.x | <https://dev.mysql.com/downloads/installer/> |

### vcpkg

```powershell
git clone https://github.com/microsoft/vcpkg C:\vcpkg
C:\vcpkg\bootstrap-vcpkg.bat
setx VCPKG_ROOT C:\vcpkg      # open a NEW terminal afterwards
```

`vcpkg.json` in this folder lists the two dependencies (`crow`, `libmysql`); CMake
downloads and compiles them on the first configure, which takes a few minutes.

### MySQL

Run the installer, remember the **root password** (a fresh Windows install
usually ends up with `root`), then put that password in `config/app.env`.

---

## 3. Build and run

Open a terminal **in `D:\Quick drop`** (VS Code: `` Ctrl+` ``).

```powershell
# 1. configure — reads vcpkg.json, builds the dependencies on first run
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug

# 2. compile
cmake --build build --config Debug

# 3. create the database and tables (asks for the MySQL root password)
powershell -ExecutionPolicy Bypass -File scripts\apply-schema.ps1

# 4. start the server — ALWAYS from the project root, so it finds
#    config/app.env and public/
.\build\Debug\quickdrop.exe
```

Or use **Terminal → Run Task** in VS Code: `1. Configure`, `2. Build server`,
`3. Run server`, `Apply database schema`.

> If your CMake generator is Ninja instead of Visual Studio, the binary is at
> `build\quickdrop.exe` instead of `build\Debug\quickdrop.exe`.

Then open <http://127.0.0.1:8080>.

### UI preview without any C++ toolchain

```powershell
node scripts/dev-server.js        # http://127.0.0.1:5173
```

Serves `public/` and mocks `/api/health`. Useful while vcpkg is still
downloading; **the real application is `quickdrop.exe`**.

---

## 4. Configuration

`config/app.env` (edit this locally):

```ini
QD_HOST=127.0.0.1
QD_PORT=8080
QD_PUBLIC_DIR=public
QD_DB_HOST=127.0.0.1
QD_DB_PORT=3306
QD_DB_USER=root
QD_DB_PASS=root
QD_DB_NAME=quickdrop
QD_DB_POOL_SIZE=8
QD_LOG_LEVEL=info
```

Real environment variables with the same names override the file — that is how
the server is configured on AWS in Phase 6. The password is never printed.

---

## 5. Testing Phase 1

Run these before moving on. Every one must pass.

### Server and database

1. `GET http://127.0.0.1:8080/api/health` in a browser:
   * `{"status":"ok", ..., "database":{"status":"up"}}` → server **and** MySQL are fine.
   * `503` with `"database": {"status":"down", "error": "..."}` → MySQL is not
     reachable or the credentials in `config/app.env` are wrong. The `error`
     field tells you exactly what the driver said.
2. Stop MySQL, call `/api/health` again → 503. Start MySQL, refresh → 200.
   (The server does not crash: connections are opened lazily.)
3. In the terminal you should see the config banner and the two URLs.

### Static files and safety

| Check | Address | Expected |
| --- | --- | --- |
| Landing page | `/` | `index.html` |
| Sign in | `/login` | `login.html` |
| Sign up | `/signup` | `signup.html` |
| Unknown page | `/nope` | `404.html` with status 404 |
| Unknown API | `/api/nope` | JSON `{"error":"not_found"}` — never HTML |
| Path traversal | `/../config/app.env` | 400/404 JSON, **never** the file |
| Traversal, encoded | `/..%2f..%2fconfig/app.env` | 404, no file |
| Wrong method | `DELETE /` | 405 JSON |

PowerShell one-liners:

```powershell
Invoke-WebRequest http://127.0.0.1:8080/api/health -UseBasicParsing | Select-Object -Expand Content
Invoke-WebRequest http://127.0.0.1:8080/../config/app.env -UseBasicParsing    # must fail
```

### Interface

Open <http://127.0.0.1:8080> and check:

1. **Laptop (1440px)** — hero fills the first screen, the demo panel on the
   right types a note and sends it to the phone pane, sections are separated by
   hairlines, nothing overlaps.
2. **Tablet (768px)** and **phone (390px)** — hero stacks with the text first,
   the header collapses to the menu button, every button is at least 44px tall,
   no horizontal scrolling.
3. **Copy buttons** — "Copy code" in the *Rooms* panel and the copy icon on the
   snippet both put the text on the clipboard and show a toast.
4. **Keyboard only** — Tab reaches *Skip to content* first, then the header
   links; focus ring is always visible; `Escape` closes the mobile menu.
5. **Mobile menu** — opens, closes on link click, `aria-expanded` flips.
6. **Reduced motion** — turn on "show animations: off" in the OS: the hero
   appears immediately and the demo shows its finished state (no typing loop).
7. **Footer pill** — reads `server ok · db up` (or `server up · db down`).
8. **Forms** — `/signup` shows the three password rules lighting up as you type;
   submitting posts to `/api/auth/register`, which Phase 1 answers with a 404
   and a clear message (the endpoint ships in Phase 2).
9. **Console** — no JavaScript errors.

---

## 6. Troubleshooting

| Symptom | Fix |
| --- | --- |
| `Could not find a package configuration file provided by "Crow"` | `VCPKG_ROOT` is not set, or configure before installing vcpkg. Run `echo $env:VCPKG_ROOT`, then re-configure with `-DCMAKE_TOOLCHAIN_FILE=C:\vcpkg\scripts\buildsystems\vcpkg.cmake` |
| `unofficial-libmysql` not found | `vcpkg install libmysql` failed — check the configure log under `build\vcpkg_configure*.log` |
| `Access denied for user 'root'@'localhost'` | Wrong `QD_DB_PASS` in `config/app.env`, or MySQL is not running |
| `Unknown database 'quickdrop'` | Run the *Apply database schema* task |
| Blank page or 404 for `/css/...` | You started the executable from another folder — always run it from the project root |
| Port 8080 already in use | Change `QD_PORT` in `config/app.env` |
| Fonts look like system fonts | Google Fonts needs internet; the fallback stack keeps the layout intact offline |

---

## 7. Project layout

```
ARCHITECTURE.md     what the system is, phase by phase
database/schema.sql every table (users, sessions, devices, rooms, items, history)
server/             all C++ (Crow routes, config, MySQL pool, static files)
public/             everything the browser downloads
scripts/            dev helpers (UI preview, schema loader)
config/             local settings
.vscode/            build / run / debug tasks
```
