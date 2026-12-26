# Ryan Howard

**AI Systems Architect | Full-Stack Software Developer | Autonomous Systems Engineer**

I design and develop distributed intelligence, local-first applications and cross-platform software across Windows, Linux, Android and the web. My work combines systems architecture, implementation, integration, software verification and technical documentation.

## Public work

- **[Sandbox Audio](https://github.com/Ryan-Howard-Dev/sandbox-audio)**: Local-first music, podcast, audiobook and ebook software. React and TypeScript, with web, Android and Tauri desktop build targets and an optional self-hosted Node.js server. Public source; beta, with on-device builds rather than published releases.
- **[Sandbox OS](https://github.com/Ryan-Howard-Dev/sandbox-os)**: Architecture, decision records and documentation audits for a Debian-based integrated operating environment. Public documentation and helper scripts; runnable core remains private and in development.
- **[Sandbox Builder](https://github.com/Ryan-Howard-Dev/sandbox-builder-docs)**: Software development and project management tools. [Rendered documentation](https://ryan-howard-dev.github.io/sandbox-builder-docs/) and [source documentation](https://github.com/Ryan-Howard-Dev/sandbox-builder-docs/tree/main/docs) demonstrate Diátaxis, Sphinx and a documented Pages workflow. Application source remains private; product in development.

## Selected engineering and quality assurance evidence

- **Sandbox Audio:** [CI run #123, 25 December 2026](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/51852924721) passed all eight jobs at `ef426689`, including lint/typecheck, 1,855 automated tests across 260 files, multi-platform builds and Android emulator playback checks. The [playback job](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/51852924721/job/160310428838) records direct audio, gapless-boundary and locker-fixture checks. This is beta development evidence, not complete manual or release acceptance. [CI run #124](https://github.com/Ryan-Howard-Dev/sandbox-audio/actions/runs/51927876703) for `a65daa33` was in progress at the 26 December review; follow the link for its final result.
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
