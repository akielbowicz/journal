

- 2026-12-29T16:52:07Z [id:5417b26050cac058bb17f740de1a5846e08ac70162d66ce1569d5a983199b221] ## Migrated from charly-vibes

- 2026-12-29T16:52:07Z [id:6d4ca74b5973da8104f064d3913e8c57c9904e3ca3192c2ab75b29d6a00af790] # dulce-de-leche env

- 2026-12-29T16:52:07Z [id:9dfbd1a3455c5d765873da90dec253f16497d5c93ceb987893ff5f299d46bbbf] ## Genesis adoption (v0.2.0+)

- 2026-12-29T16:52:07Z [id:8863c5c3dd446c6f8897c81161a81fd292e2fb68c6a9e9c8f87ccd07a8e18495] Uses these genesis v0.4.0 modules:
  - guide (CliVerbosity progressive -v/-vv/-vvv, CliFormat auto-detect --json for pipes)
  - cli (generate_completions, maybe_print_version_json)
  - config (DdlConfig implementing ConfigFile trait)
  - fixture (in tests/)
  - aix (agents_block generation)
  - envelope, doctor, status, suggestions, suite_linter (pre-existing)

- 2026-12-29T16:52:07Z [id:847edb9c2b938410b5d4d4ca76d3c3065f1923b454c4c41334d30b480264ef27] ## Important CLI behaviors

- 2026-12-29T16:52:07Z [id:ed0d0ed53d26c1e9cd9f8015988f6744e5843e1c3405a4588ae20d356ceaa335] - Output format auto-detects: TTY → human, piped/redirected → JSON envelopes
  Use `--human` to force human output in non-TTY contexts
  - Verbosity uses counts: `-v` = verbose, `-vv` = debug
  - All commands support `--json` except `completions` (always plain shell text)
  - `ddl scope` also supports `--json` (returns `{"ddl_dir": "...}"}`)

- 2026-12-29T16:52:07Z [id:6ac770d972803665ba963149e51310b20a82b4584dd483f08f59b42fc316ec78] ## Windows install-path gotchas (DDL-71i/DDL-2rb, smoke-verified 2026-09-15)

- 2026-12-29T16:52:07Z [id:0703580035f6a81076e53e0138679fe25a414a34aa8ceb46ed58c00096bc3005] - LockFileEx byte-range locks (fs2 lock_exclusive) block EVERY other handle on
  Windows, including one in the same process — never reopen a file you hold a
  lock on; do all I/O through the locking handle (read_manifest_from /
  write_manifest_to in dot_ddl.rs). Deterministic os error 33, invisible on
  Unix. with_sharing_retry (exponential, 6 attempts) covers genuine AV locks
  on open/lock only.
  - secrets.GITHUB_TOKEN is NOT auto-exposed as an env var in Actions steps —
  set `GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}` at job level for ddl's
  github_client() (DDL-2rb) to activate; otherwise shared-runner IPs exhaust
  the anonymous 60 req/hr quota and installs 403 intermittently.
  - Workflow events from the default GITHUB_TOKEN do not trigger other
  workflows: release-published smoke never auto-fires for releases created by
  the release workflow — dispatch manually (ddl_version input) or give the
  release workflow a PAT.
  - Expand-Archive requires a .zip extension; Git Bash's GNU tar cannot read
  zip. macOS tar.gz extraction drops the exec bit — chmod +x after untar.
  ## bd / beads (updated 2026-09-28)
  - `bd dolt push` requiere **bd ≥1.3.0**: 1.0.4 tiene un bug upstream en embedded mode (`git rev-parse --show-toplevel` en contexto bare → exit 128). Schema migrada v32→v66 el 2026-09-28 (esta máquina = migrador designado). Otras máquinas: `bd bootstrap`, NO `migrate`.
  - El wrapper ICU `~/.local/bin/bd` fue eliminado (apuntaba a Cellar/bd/1.0.4, borrado por el upgrade). `bd` = brew 1.3.0.
  - `bd init --from-jsonl` importa el JSONL **commiteado**, no el working tree. Borrar `.beads/embeddeddolt` a mitad de sesión + re-init = pérdida silenciosa de issues no exportados; el auto-export posterior registra la regresión en git. Borrar el DB solo con export explícito previo.
  - `no-db: true` en `.beads/config.yaml` NO es un storage mode en bd 1.x (solo "no abrir la DB por invocación"); Dolt es el único backend. Corregido con nota en el config.
  - `issues.jsonl` está gitignoreado como `.beads` pero trackeado → `git add -f` necesario.
  - Registry ddl v0.6.0: bd + openspec agregados (bd: binary assets `beads_*` con binario `bd`, sin cargo fallback — `beads` en crates.io es crate no relacionado; openspec: npm scoped `@fission-ai/openspec`).
  - Arquitectura decidida (evaluada y descartada): NO importar los CLI tools como libs en ddl — orchestrator + subprocess; la única frontera lib correcta es genesis. Release = `git tag vX.Y.Z && git push --tags` (GHA: 3 builds + crates.io + tap/scoop; TAP_GITHUB_TOKEN sigue sin configurar → tap falla, ver DDL-2um).

- 2026-12-29T16:52:07Z [id:ced4c83aa7f2fe3e12e056251f0722bb75cb60c731327028fb497649d09d5c63] ## 2026-10-05 — pre-push conformance scans sibling repos
  `tests/standard_conformance.rs` iterates ALL_REPOS = org siblings resolved as `../<name>` next to the ddl repo. If any sibling misses a required artifact (e.g. specodelic missing `llm.txt`), the local pre-push gate fails even though GitHub CI passes (siblings absent in CI checkout). Fix belongs in the sibling repo, not ddl.
  Confirmed 2026-10-05 17:58: fixing the sibling (specodelic-mvl: llm.txt at root) cleared the local pre-push gate — pending ddl commit pushed. Don't patch ddl's conformance test to skip siblings.

- 2026-12-29T16:52:07Z [id:4feeffef728d7e3bbbff577ba6f4a7dd0f3907d91858ee76cc9047a821edcf88] ## 2026-10-13 — generated docs surfaces & llm-file pair
  `docs/src/release.md` and `docs/src/ecosystem-map.md` are **gitignored and generated** by `.github/workflows/docs.yml` pre-build steps ("Generate release-status page from Cargo.toml" / "Generate ecosystem landing page") — never hand-edit; local stale copies (e.g. release.md saying v0.7.0) are not deployed bugs. Enforced by `tests/standard_conformance.rs` §6.
  Both `llms.txt` (machine index) **and** `llm.txt` (narrative summary) are required at repo root by §3 — deleting either fails `s2_llms_txt_at_root`; both now carry role cross-reference headers (edit both or neither).
  fotos-mcp and the `fotos` desktop-app cask are **out of ecosystem scope** since v0.8.0 — keep them out of current-facing docs (README, ecosystem map, llm files); historical mentions only in CHANGELOG/design/archives (precedent: openspec 2026-09-29-update-spec-tool-tables).
