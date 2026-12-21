# Hi, I'm Danila Domchenkov

**Software & Indie Game Developer | Applied Mathematics (BSc) • Mechatronics & Robotics (MSc) • Economics (Postgrad)**  
Based in Vietnam (`UTC+7`) · Open to **100% Remote** roles worldwide *(APAC / UAE / EMEA / Australia business trips)*

---

### Core Technical Stack

- **Languages:** `Python` · `C#` · `C++` · `GDScript` · `JavaScript` · `SQL`
- **Backend, API & Data:** `FastAPI`, `SQLAlchemy 2.0`, `Alembic`, `Pydantic v2`, `MySQL`, `SQLite`, `Docker Compose`, Async Task Orchestration & `Idempotency-Key` APIs
- **Game & Cross-Platform Engineering:** `Godot 4` (`4.x–4.7.2`, Android & HTML5/WebAssembly), `Unity`, Custom `AudioWorklets`, Android Lifecycle / JNI (`Java`), `AdMob` (`UMP/GDPR`, `app-ads.txt`), `Google Play Billing`
- **Mathematics, Simulation & Solvers:** `NumPy`, `SciPy`, `SymPy`, `Matplotlib`, Kinematics & Differential Equations, Numerical Optimization, A* & 64-Bit Bitboard Search, Monte Carlo Balance Simulation
- **Quality & Workflow:** Automated Headless Testing (`pytest`, Godot CLI suites), GitHub Actions CI, Hardware Memory & Frame-Time Profiling, Git

---

### Featured Public Repositories

| Repository | CI / Status | Stack | Highlights |
|---|---|---|---|
| **[fastapi-async-job-hub](https://github.com/Dottyl/fastapi-async-job-hub)** | [![Backend CI](https://github.com/Dottyl/fastapi-async-job-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/Dottyl/fastapi-async-job-hub/actions/workflows/ci.yml) | `Python`, `FastAPI`, `SQLAlchemy 2.0`, `MySQL`, `Alembic`, `Docker` | Async task orchestration & SQL analytics API: Repository Pattern, `Idempotency-Key` SHA-256 replay/conflict detection, exponential backoff retries, append-only audit trail, Ruff + Alembic + `pytest` CI. |
| **[godot-game-architecture-kit](https://github.com/Dottyl/godot-game-architecture-kit)** | [![Godot CI](https://github.com/Dottyl/godot-game-architecture-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/Dottyl/godot-game-architecture-kit/actions/workflows/ci.yml) | `Godot 4.7.2`, `GDScript` | 6 decoupled production modules extracted from shipping games: async `LazyCode` loader, `HMAC-SHA256` atomic `SaveStore`, zero-orphan `NodePool`, WCAG 2.1 RGB theme solver, immutable `Resource` configs & signal FSM (`51` headless assertions). |
| **[robotics-math-sim-python](https://github.com/Dottyl/robotics-math-sim-python)** | [![Python CI](https://github.com/Dottyl/robotics-math-sim-python/actions/workflows/ci.yml/badge.svg)](https://github.com/Dottyl/robotics-math-sim-python/actions/workflows/ci.yml) | `Python`, `NumPy`, `SciPy`, `SymPy`, `Matplotlib`, `pytest` | Planar N-link manipulator FK/IK (analytic 2R + adaptive Damped Least Squares), Yoshikawa manipulability ellipses, C² quintic planning, closed-loop `RK45` ODE tracking (`0.008 mm` max error), and exact symbolic Jacobian verification (`21` tests). |
| **[patternfall-web](https://github.com/Dottyl/patternfall-web)** | **[Play Live →](https://dottyl.github.io/patternfall-web/)** | `Godot 4`, `WebAssembly`, `AudioWorklets` | Solo-developed spatial block puzzle featuring a 3D `5×5×5` Cube mode, 64-bit bitboard search, and custom single-threaded WebAssembly audio pipeline. |
| **[dottyl.github.io](https://github.com/Dottyl/dottyl.github.io)** | **[Live Site →](https://dottyl.github.io/)** | `HTML5`, `GitHub Pages`, `AdMob` | Studio showcase hub for 6 cross-platform mobile/web games, store screenshots, privacy policies, and `app-ads.txt` publisher verification. |

---

### 2+ Years of Godot 4 Engineering (6 Solo-Developed Games)

Over the past **2+ years**, I designed, engineered, profiled, and prepared **6 complete cross-platform titles** under **Dottyl** (`Charm Atlas`, `Patternfall`, `Animals Jump`, `Bolt Out`, `Wall Hop Critters`, `Lights Out Agent`) — owning gameplay logic, level-generation algorithms, rendering pipelines, audio systems, localization (12–13 languages), monetization (`AdMob`/`UMP`, Play Billing), and automated tests end-to-end.

*(Full game source repositories are kept private ahead of store launches; reusable engine modules are open-sourced in `godot-game-architecture-kit`.)*

**Selected Production Engineering Benchmarks:**
- **Android Memory & Rendering Optimization:** Migrated mobile titles from `Mobile/Vulkan` to `GL Compatibility` (OpenGL ES 3.0) and replaced stepping `CanvasGroup` overlays with analytical veil layers — cutting runtime memory on Android 16 from **`618 MB → 351 MB PSS`** (`GL mtrack 310 → 128 MB`, APK `45.5 → 33.0 MB`).
- **Frame-Budget & Pooling:** Replaced per-scroll redraws and runtime instantiation with pooled scrolling segments and `Object Pool` reuse (`95%` hit rate), lowering peak frame time **`4.1×`** (`7.89 ms → 1.93 ms`) across `0 → 3,600 m` with `0` orphan nodes.
- **Custom Puzzle & Search Solvers:** Engineered a `WorkerThreadPool` A* hint engine (`~8,000 states/s` in GDScript + offline exact Java solver), a 64-bit bitboard move searcher (`0.05–0.39 ms`), and lock-corridor constraint generators (`100%` solvable, `< 2.2%` random-click win rate).
- **WebAssembly & iOS Safari / Brave Patches:** Eliminated `24.5 MB/s` redundant ring-buffer cloning in Godot 4 single-threaded WebAudio (`64×` bandwidth drop via `postMessage` patching), bypassed iOS Silent-Mode audio muting (`navigator.audioSession`), and added content-hash cache busting.
- **Android Native Reliability:** Diagnosed and mitigated Godot 4.7.2's exit `SIGABRT` (`pthread_mutex_lock on destroyed mutex`) via safe process teardown and custom `GodotApp.java` lifecycle handling, plus `ONLY_LAYER` viewport culling to sustain locked **60 FPS** during startup video intros on budget devices (Samsung Galaxy A03).

---

### Background

- **2+ years** — Independent Game & Cross-Platform Software Developer (**Dottyl**): 6 titles across Android & WebAssembly
- **6 years** — Mathematics, Computer Science & Physics Teacher (**GBOU School No. 2120, Moscow**)
- **10+ years** — Private Tutor in Higher Mathematics, Algorithms & Programming

### Contact

- **LinkedIn:** [linkedin.com/in/danila-domchenkov-907914455](https://www.linkedin.com/in/danila-domchenkov-907914455/)
- **Email:** vietnamwithdanila@gmail.com
- **Studio Hub:** [dottyl.github.io](https://dottyl.github.io/)
