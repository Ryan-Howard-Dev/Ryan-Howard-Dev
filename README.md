# Ryan Howard

**AI Systems Architect | Full-Stack Software Developer | Autonomous Systems Engineer**

I design and develop distributed intelligence, local-first applications and cross-platform software across Windows, Linux, Android and the web. My work combines systems architecture, implementation, integration, software verification and technical documentation.

## Public work

- **[Sandbox Audio](https://github.com/Ryan-Howard-Dev/sandbox-audio)**: Local-first music, podcast, audiobook and ebook software. React and TypeScript, with web, Android and Tauri desktop build targets and an optional self-hosted Node.js server. Public source; beta, with on-device builds rather than published releases.
- **[Sandbox OS](https://github.com/Ryan-Howard-Dev/sandbox-os)**: Architecture, decision records and documentation audits for a Debian-based integrated operating environment. Public documentation and helper scripts; runnable core remains private and in development.
- **[Sandbox Builder](https://github.com/Ryan-Howard-Dev/sandbox-builder-docs)**: Software development and project management tools. [Rendered documentation](https://ryan-howard-dev.github.io/sandbox-builder-docs/) and [source documentation](https://github.com/Ryan-Howard-Dev/sandbox-builder-docs/tree/main/docs) demonstrate Diátaxis, Sphinx and a documented Pages workflow. Application source remains private; product in development.

## Selected engineering and quality assurance evidence

- **Sandbox Audio:** [CI run #158, 29 December 2026](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52509616510) passed all eight jobs at [`93035ed`](https://github.com/Ryan-Howard-Dev/sandbox-audio/commit/93035ed61658f6903deef0818f6519f0c79de24b). Evidence includes [1,958 automated tests across 275 files](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52509616510/job/162451780196), multi-platform builds, [Android emulator playback](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52509616510/job/162452771600) and a [persisted-preference restart regression](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52509616510/job/162452771726) confirming one nondefault display setting survived force-stop/relaunch. This is beta development evidence, not complete desktop/mobile/TV, commercial streaming or signed-release acceptance. Earlier [run #157](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52504664509) (1,950 tests/274 files), [run #155](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52475246863) (1,930 tests/273 files), [run #154](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52471041563), [run #153](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52412134215), [run #152](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52405497721), [run #151](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52374858232), [run #144](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52303813207), [run #143](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52300602567) (1,918 tests/271 files), [run #142](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52300027879) (1,918 tests/271 files), [run #141](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52290602112) (1,918 tests/271 files), [run #140](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52285388940) (1,914 tests/271 files), [run #139](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52278587892) (1,912 tests/271 files), [run #138](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52274146378) (1,912 tests/271 files), [run #135](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52192731893), [run #129](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/52095250003), [run #127](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/51933348753) and [run #123](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/51852924721) remain historical evidence.
- **Recent Sandbox Audio source improvements:** The [locker album-art repair update](https://github.com/Ryan-Howard-Dev/sandbox-audio/commit/4fbcff8ae69a228e059c56b394a5e73e017bdb41) indexes repair rows once; a controlled 10,000-row synthetic fixture reduced row-ID reads from 9,500,500 to 20,000 with unchanged repair outputs. The [stored-profile startup correction](https://github.com/Ryan-Howard-Dev/sandbox-audio/commit/3d3899494a60f40822d6703e7cab66d7ed4e893d) ignores malformed identity rows while retaining valid profiles; controlled source checks improved from 3/7 to 7/7. These are source-level tests, not measurements of physical startup performance or native desktop acceptance. The [play-history pagination correction](https://github.com/Ryan-Howard-Dev/sandbox-audio/commit/93035ed61658f6903deef0818f6519f0c79de24b) uses a bounded read-only IndexedDB cursor; all eight new pagination regression tests passed in CI #158. This is automated regression evidence, not a physical-device performance measurement.
- **Regression example:** [Playlist restoration fix](https://github.com/Ryan-Howard-Dev/sandbox-audio/commit/4ee14420c45ec260ed0e39e8f01fc394ec39f90d) preserved empty playlists and explicit descriptions. A separate independent synthetic fixture review improved from 5/10 baseline checks to 10/10 after correction; [public CI #113](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/51753777859) passed. Synthetic regression evidence, not a personal manual-device test.
- **Sandbox OS:** [launcher catalogue discrepancy](https://github.com/Ryan-Howard-Dev/sandbox-os/issues/2) and [Spread documentation status drift](https://github.com/Ryan-Howard-Dev/sandbox-os/issues/1) illustrate evidence-linked defect tracking. Both are open; current native behaviour has not been established by these historical reports.
- **Sandbox Builder:** [documentation build and deployment run](https://github.com/Ryan-Howard-Dev/sandbox-builder-docs/actions/runs/51684112927) provides inspectable evidence for the public documentation workflow, not the private application runtime.

## Other projects in active development

- **Orion**: Integrated personal intelligence and multi-device software ecosystem.
- **DeMicroBots**: Independent distributed intelligence and organisational execution infrastructure, designed around reusable specialist capabilities, collective execution and independent verification.
- **The Director**: Autonomous task execution, orchestration and production coordination software.
- **Collective Brush Engine**: Collective specialist intelligence for digital art, 3D modelling and animation.
- **Sandbox Wrestling**: Wrestling video game and management simulation.
- **Orion News**: News production and broadcasting platform.
- **Orion Simulation**: Interactive simulation and virtual environment technology.
- **Monster Maker**: Digital character creation and development software.

## Technical focus

- **Software engineering:** TypeScript, JavaScript, React, Node.js, Python, SQL and responsive interfaces.
- **Systems and devices:** Local-first software, distributed execution, AI integration, Tauri, Capacitor and Android.
- **Verification and documentation:** Automated testing, independent review, architecture decision records and operator guides.

The public repositories show inspectable code and documentation. Other selected projects remain in active development; private demonstrations are available upon request.
