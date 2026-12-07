# Working on the factory source

This repository contains the AI Software Factory's source; it is not a consumer project that needs factory
setup. Make changes directly to the source, related documentation and tests. Do not invoke `/sf-setup` or
require the `sf-*` workflow to change this repository unless the user explicitly asks for it.

Skills and worker profiles are authored under `src/`. Install them only into a separately chosen
host or consumer project, following `docs/installation.md`. The consumer instruction template is
`factory-instructions.md`, not this file. See `CONTRIBUTING.md` for the source workflow and tests.
