## 2026-12-11
- 2026-12-11 [ ] oci-email: consider DMARC p=quarantine (SPF+DKIM pass; upgrade when ready to enforce) + set From display names in senders. (19:31)
- 2026-12-11 [ ] rotate typesafe + openrouter API keys — values printed into session log during `chezmoi.toml` dump (2026-12-11 OCI email session). (18:05)
- 2026-12-11 [ ] oci-email: wire Postfix relay (relayhost smtp.email.us-ashburn-1.oci.oraclecloud.com:465, sasl_passwd from chezmoi [data.oci_email]) on whichever box needs system mail — optional, on demand. (18:05)

## 2026-12-08
- 2026-12-08 [x] magcubic: repoint Jellyfin server to pi4b — DONE 21:2x, user confirmed working; verified in pi4b Devices table: 'Jellyfin Android TV'/ADT-3 last-activity timestamps fresh at cutover. Server: `https://192.168.18.40:8920`. (20:58)
- 2026-12-08 [x] jellyfin-pi4b: Dashboard → Scan All Libraries once after clients connect — 12.x post-upgrade requirement (alternate versions regroup on scan). DONE 2026-12-09 (scheduled run 12:01, plus a manual refresh) — and it is what broke the library: the scan dropped the migrated `CollectionFolder` rows pointing at the Docker-era `/config/root/default`; library root repointed to `/var/lib/jellyfin/root/default` and shells re-materialized 2026-12-09 21:5x, user confirmed. See log 2026-12-09 Session:21:32. (20:58)
- 2026-12-08 [x] pi3bp: alfa-gateway — KILLED on user order 21:1x (container + node:22 image + stray alpine:latest removed; docker now empty; `/srv/alfa` workspace 245M KEPT — source/config/dist + gateway.toml live there; six provider API keys lived only in container env, destroyed, not copied anywhere). (20:58)
- 2026-12-08 [x] pi3bp: decommission old jellyfin docker stack — DONE 21:0x (container rm'd, both images rm'd ~736MB, `~/jellyfin/` compose dir + `/srv/jellyfin/` 403M config/cache/backups deleted; NFS exports + alfa-gateway untouched; pi4b NFS read verified). (20:58)

## 2026-12-07
- 2026-12-07 [ ] jetson: DHCP Static reservation 192.168.18.42 in Huawei EG8021V5 — fleet convention (pi3bp .185 / pi4b .40 already pending too). (20:32)
- 2026-12-07 [ ] hardware: buy USB3 UHS-I SD card reader (~$10) — SY-T18 (serial 121220160204) condemned after silently corrupting a JetPack flash write (whisper rule 2026-12-07); also decide discard vs keep of the dead 64GB card (unrecovered read @ sector 0). (20:32)
- 2026-12-07 [ ] jetson: sshd hardening — mirror pi4b's drop-in (`/etc/ssh/sshd_config.d/50-disable-password.conf`: PasswordAuthentication no, KbdInteractiveAuthentication no, PermitRootLogin no) now that key auth works (`ssh jetson`). (20:32)
- 2026-12-07 [ ] jetson: install tailscale to join the fleet mesh; Immich deferred until storage decision (USB SSD vs NFS from pi3bp — never SD card). (20:32)

## 2026-12-05
- 2026-12-05 [ ] adguard-pi: change AGH admin password (UI http://192.168.18.186:3000) + Linux password (`ssh -i ~/.ssh/id_ak sasha@192.168.18.186` → `passwd`) — bootstrap pw exposed in session chat. (22:52)
- 2026-12-05 [ ] adguard-pi: confirm DHCP Static IP reservation in Huawei EG8021V5 (b8:27:eb:44:b2:74 → 192.168.18.186) — else a Pi reboot may drift its IP and break LAN DNS. (22:52)
- 2026-12-05 [ ] adguard-pi optional: add Hagezi Pro blocklist (filtering UI, https://hagezi.net/dns/pro.txt); `Host adguard` block in chezmoi ~/.ssh/config with IdentityFile id_ak. (22:52)

- 2026-04-11 [ ] Commit or discard the remaining `.gitignore` change in `nayra` after deciding whether local artifacts should be shared repo-wide

## 2026-11-21
- [ ] catitas: re-auth expired provider tokens — kimi (401), meta (403), perplexity (401), qwen (unauthorized), per sync-log 2026-11-21 10:02; after re-auth run `catitas classify _conversations --retry-dead` for the 3 dead-lettered entries. (10:44)
- [ ] pinky upstream: drift scan flags corpus `runs/` dir as Unregistered — add `runs` to `CATITAS_INFRA_DIRS` in pinky/drift_check.py (spec-governed: openspec inventory-drift). (10:44)
- [ ] sessions-in-repo pilot: wire pi (`.pi/settings.json` → `sessionDir: ".pi/sessions"`) + omp (direnv `PI_CODING_AGENT_SESSION_DIR=$PWD/.omp/sessions`) in one repo (canticos), gitignore both session dirs; roll out to the 14 pipeline repos if it sticks. (13:51)

# Inbox

## 2026-11-27
- 2026-11-27 [~] podras upstream: watch gastownhall/beads#8641 (metadata filing guard) — implement PR in the ready clone ~/para/areas/dev/gh/charly/beads once maintainers pick the guard shape; push authorized podras-only, beads needs explicit go-ahead. Handoff: turu branch resume-beads-8641. (17:43)
- 2026-11-27 [ ] podras: CORR-003 as a deliberate openspec change (from older handoff; admission is a human call). (17:43)
- 2026-11-27 [ ] genesis fleet-adoption remaining rows in podras: sunshine, funkalization-62, bajan bump, wildcard wrap v1 (per genesis openspec add-fleet-adoption-plan tasks). (17:43)

## 2026-11-11
- [ ] borradores: fix bug en note-from-file/note-stdin ($categoria referenciada como var bash bajo set -u explota) — una línea en el justfile. (21:58)
- [x] borradores: purga de historia pública HECHA con autorización ("ok purge", 2026-11-11 ~22:05): reset --hard 35df7b2 + push --force-with-lease + reflog expire + gc local. Los 3 commits (6aa1b2c/2893b22/8b4b1d9) fuera de todas las refs locales y del remoto. Caveat pendiente: GitHub puede servir los SHAs viejos por cache hasta su GC — pedir purga a GitHub Support si el acceso por SHA preocupa.

## 2026-10-26
- [ ] cloudflared security: check ALL other hosts/containers on the Cloudflare account for cloudflared < 2026.10.2 (dashboard > Networking > Tunnels > connectors) and upgrade them too. (16:23)
- [ ] cloudflared security: verify the tunnel's HTTPS origins don't chain to affected eMudhra/emSign certs — upgraded cloudflared rejects them; fix by replacing the origin cert, never `noTLSVerify`. (16:23)
Quick capture for unsorted tasks, thoughts, and follow-ups.
Process regularly — migrate items to projects, areas, or resources, or schedule them.

---

<!-- New entries go below, newest first, with date prefix -->

- 2026-11-26 [ ] bluefin power-off: read the EC console for the 2026-11-26 12:00:56 cut — it survives AP power-off and usually names the cause. Needs root (no passwordless sudo): `sudo mount -t debugfs none /sys/kernel/debug && sudo cat /sys/kernel/debug/cros_ec/console`, or `sudo ectool --interface=lpc console` / `ectool chipinfo` (reset flags). (12:20)
- 2026-12-06 [x] bluefin fwupd check: `fwupdmgr get-updates` reports System Firmware + Fingerprint Sensor at latest available (history shows only a fingerprint update ever applied) — LVFS has no newer EC/BIOS fix. Abrupt power-offs now Oct 28, Nov 18, Nov 26 12:00, Dec 6 17:04 — identical signature each time: journal cut mid-line, wtmp `crash`, no panic/pstore/thermal, charged battery. EC console read (2026-11-26 task below) is the primary diagnostic path. (17:20)
- 2026-11-26 [ ] bluefin: arm capture so the next abrupt power-off leaves evidence — `kernel.hardlockup_panic=1`, `kernel.softlockup_panic=1`, enable kdump (`kexec_crash_loaded` was 0; pstore empty). (12:20)
- 2026-11-26 [ ] bluefin: fix the silently-denied hibernation — logind requests hibernate all day and Secure Boot lockdown refuses it (`Lockdown: systemd-logind: hibernation is restricted`); decide lid/idle policy (suspend-to-idle) instead of a policy that always no-ops. (12:20)
- 2026-11-25 [ ] bogart: align the spk pin with dir-mode lint attribution — `.espectacular/config.toml` pins spk 0.10.0 while the installed binary is 0.14.0; ah v0.12.4's dir-mode bridge needs an spk that emits per-issue `file` fields, otherwise it takes the named `spk-bridge-fallback` path and stays per-file (correct, but slow). Verify what bogart's CI installs, then bump the pin. (20:23)
- 2026-11-25 [ ] bogart: profile the ~420s `ah check` row — the rule-of-5 review found no spk-lint path in ah's check code (zero refs; `ah check` = 0.02s locally), so the consumer-side cost is still unattributed and may be a second O(N²) hot path (contract scan? stale-detection?). Worth a spawn-timing pass like the lint one. (20:23)

- 2026-10-09 [ ] evallerina: deliver the status report requested via project-status-report — session closed before drafting; audience/reporting period/baseline commitments still unknown (evidence already gathered: commit log, bd, wai status — see log 2026-10-09 Session:20:43)
- 2026-10-09 [ ] charly pain/: act on toolpath autopsy verdict — design the three enforcement layers for agents (file read-lock, structured error channel, script wall-clock budget); nushell/typed pipes ruled secondary in the analysis (pain/report.org, corpus reproducible via archive-v1 pipeline)

- 2026-09-29 [ ] genesis: wire select→run loop in lefthook hooks — unblocked 2026-09-30: testaruda `exec` shipped in v0.5.0 (gh-26 closed) and multi-line feedback stdin fixed in genesis-vibes 0.8.1 (gh-27 closed, regression pinned in testaruda)
- 2026-09-29 [ ] bd upstream: 1.3.0's `bd setup --print` template still ships `bd dolt push # Sync with remote when authorized` — file issue asking bd to drop it when `no-db: true` (agents keep echoing it)
- 2026-09-29 [ ] fotos: broken pre-push hook — lint/test need leptonica/pipewire via distrobox and fail in 0.31s outside it; fix hook (or its distrobox detection) — currently every push needs --no-verify
- 2026-09-29 [ ] suite: per-repo bd stores work again post-migration — re-point cross-repo genesis edges off charly-7f5 (suite index) into the per-repo stores when convenient

- 2026-09-25 [ ] whisper workspace hygiene: legacy colon-key dirs in live `~/.whisper/repos/` (cv:charly-vibes, ak:akielbowicz, sk:sashakile) + stale mirrors in jornal `archive/whisper/` — run `turu doctor` → `turu consolidate` in the live workspace, then re-sync or prune the journal archive copy
- 2026-09-17 [ ] REPLy.jl: stale untracked `aek-analysis/` (Aug 7 progressive-eval plan, 5 waves) — commit to a branch, file in beads, or delete
- 2026-09-17 [ ] REPLy.jl infra: local/remote tag `v0.3.0` divergence makes `git pull --rebase` warn (would clobber) — retag or force-fetch
- 2026-09-17 [ ] REPLy.jl infra: `bd dolt push` broken — dolt internal error "this operation must be run in a work tree"; beads state still synced via git-committed issues.jsonl

- 2026-09-15 [ ] incitaciones: use file-headers convention in an external codebase, then promote status tested → verified (evidence needed for the final promotion)
- 2026-09-15 [ ] microdancing: choose workshop primary buyer persona (HR/L&D non-coders vs CTO engineers vs lab directors) — fork determines curriculum design
- 2026-09-15 [ ] microdancing: gather Argentina market data for workshop pricing/verticals (CONICET, universities, biotech/agtech, YPF-Tec) — corpus has no LatAm data, flagged in dossier §6/§7
- 2026-09-15 [ ] microdancing: pick concrete stack for workshop content (Claude Code / Cursor / etc.) — corpus deliberately tool-agnostic
- 2026-09-15 [ ] cleanup: delete /var/home/sasha/scratch (all committed on microdancing data/conference-analysis) or keep raw VTTs only

- 2026-09-09 [ ] fck: eval `negative` case showed glm-5.3-flash over-firing the decoder on swear-in-sentence (kit arm) — consider hardening the skill `description` boundary or accepting the false-positive rate
- 2026-09-09 [ ] fck: run full sonnet (~anthropic/claude-sonnet-latest) across all case kinds — only `trigger` was rerun after the pinned-id 404s
- 2026-09-07 [ ] microdancing: congelar un usage_report para el post y actualizar cifras citadas en `drafts/post-principal-resoluciones.md` (cita números v4 viejos: 133,819 reqs / $366.20; actuales v4.1: 135,436 reqs / $369.58 real / 9.19B cache-read). El cutoff de datos avanza solo — citar "datos al <fecha>"
- 2026-09-07 [ ] microdancing: renombrar `data/usage_report_v3.json` a `usage_report_v4.json` (script es v4.1, nombre desalineado) y actualizar el script + drafts que lo referencien
- 2026-09-03 [ ] In `phormasci.github.io`, fix broken `pr-preview.yml` deploy-preview: regenerate fine-grained PAT with access to `PhormaSci/pr-site-preview` and update the `PREVIEW_REPO_TOKEN` secret (broken since 2025-12, "could not read Username")
- 2026-09-03 [ ] In `phormasci.github.io`, add Cloudflare Pages auto-deploy to `static.yml` (`wrangler-action` + `CLOUDFLARE_API_TOKEN` secret) so merges to main ship to phorma.sh without manual `just deploy`
- 2026-09-01 [x] incitaciones: cut npm release (`npm version minor` + push tag) so `pi install npm:incitaciones` users get the reworked cartography HTML export + fixed docs; verify `git tag -l` after versioning (fragile tag gotcha) — DONE v0.8.0, published 2026-09-02 (incitaciones-ba6)
- 2026-09-01 [ ] Upstream the 8 journal-specific skills (archive, capture, jlog, migrate, morning, standup, weekly, wrap-up) into incitaciones so `resources/skills/` can be retired
- 2026-09-01 [ ] Report incitaciones bug: `/next` mis-parses `git@host:` remotes into junk dirs (`repos/gh/`, `repos/github.com/`, `repos/ak:akielbowicz/`)
- 2026-09-01 [ ] Enforce HTTPS on GitHub Pages for `ak.saxa.xyz` once the cert provisions (`gh api -X PUT repos/akielbowicz/journal/pages --input - <<< '{"https_enforced": true}'`)
- 2026-09-01 [ ] Optionally trim `resources/skills/` deprecated snapshots to just the 4 upstream-derived ones (close/next/park/renew)
- 2026-07-28 [ ] Workflow: when implementing tickets, follow TDD → Ro5U → fix → commit → next cycle
- 2026-05-12 [ ] In `charly/espectacular`, persist the AI-dev ecosystem gap analysis as a parent document and link the `add-spec-assertions` epic plus feedback-loop tickets back to it.
- 2026-05-12 [ ] In the `charly` ecosystem, open the deferred observability work with a harness-agnostic scope covering Pi, Codex, and Claude Code trace collection.
- 2026-05-12 [ ] In the `charly` ecosystem, create placeholders for the still-deferred gaps: dependency validation and context curation.
- 2026-05-04 [ ] In `clojnder`, after Binder picks up commit `9e243ff`, verify the `/user/<session>/clay-preview/*` routes work end-to-end and consider adding explicit image/version metadata for easier in-pod debugging.
- 2026-04-30 [ ] In `clojnder`, fill in `openspec/project.md`, decide whether to configure `.wai/resources/agent-config/.projections.yml`, and create the first tracked change/task
- 2026-04-28 [ ] In `SundaeVolatility`, decide whether untracked `src/` and `tests/` should be committed, ignored, or cleaned up
- 2026-04-28 [ ] In `incitaciones`, decide whether the local `content/compiled/` output should be cleaned, gitignored, or intentionally tracked
- 2026-04-24 [ ] In `paranoid`, manually verify UsageAudit usage-access Settings handoff and overnight battery snapshot behavior on a device
- 2026-04-20 [ ] In `incitaciones`, confirm whether removing tracked `pi-package/` files was intended; if not, restore the directory and adjust ignore/local workflow instead of deleting repo content
- 2026-04-17 [ ] In `sxAct`, decide whether to clean up the tracked `.beads/backup/backup_state.json` churn (`sxAct-hk8w`) or leave it as accepted repo noise
- 2026-04-17 [ ] In `atril`, review and approve the `add-unified-repo-reader` OpenSpec change, then turn it into `bd` work items and a first implementation slice
- 2026-04-16 [ ] In `atril`, create the first `wai` project and seed initial `bd` / OpenSpec work items
- 2026-04-11 [ ] Try `amdgpu.dcdebugmask=0x10` kernel param to disable PSR — workaround for recurring DMCUB firmware crash on Framework 13 AMD
- 2026-04-11 [ ] Check Framework community forum for Phoenix1 DMCUB freeze fixes and track linux-firmware updates
- 2026-04-09 Fix `.agents/`, `.gemini/`, `.config/amp/` to symlink to `.config/agents/skills/` instead of being copies (via `incitaciones install`)
- 2026-07-27 [~] In `charly`, decide whether to adopt `bd --global` shared-server for cross-repo dependency tracking; if yes, encode the genesis critical path there and close `charly-7f5` suite-index ticket. (Suite-index ticket is the interim authoritative graph.)
- 2026-07-27 [ ] In each charly-vibes tool repo (wai/dont/pretender/espectacular/testaruda/crua/livin/vampiro/genesis), commit the uncommitted openspec proposal files for `adopt-genesis`/`depend-on-genesis`/`add-genesis-foundation`/`add-feedback-subcommand`.
- 2026-07-27 [ ] When `genesis` tags v0.1.0, unblock the 8 adopter tickets and re-point `dont-2j6o`'s child adoption issues at the per-repo `adopt-genesis` proposals before closing it.
- [~] ~~microdancing: agregar workshop/ (skill_management_practices, skills_dossier, research_labs_addendum) a la tabla de contenidos del README de conference-analysis~~ — 2026-09-18: conference-analysis se extrajo al repo `tv` (raíz); hacer TOC ahí si aplica
- 2026-09-16 [ ] Run `projector-queue` for real — queue holds Ludwig 2024 S01 (6 eps) + Ted Lasso S04E07; `-- --remux` suffices for Jellyfin (direct-plays HEVC, encode only for USB-projector)
- 2026-09-17 [x] insta: anchor `base_commit` metadata on all 31 beads tickets after the first commit lands (issue-review PRE-003/004 pre-flight needs it). — done at insta 4a8c5e5
- 2026-09-18 [ ] In `wai`, run `bd bootstrap` to re-clone the diverged dolt remote (`refs/dolt/data` has no common ancestor with local history) or force-push if local is authoritative
- 2026-09-17 [ ] Email sysadmins@gnu.org asking to remove the IP block on 186.148.206.6 (gnu.org silently drops our packets; draft ready in session notes)
- 2026-09-20 [ ] pretender: sync the beads no-db commit (02d1a56) to other machines and set `no-db: true` there BEFORE running any bd command (stale dolt DB would diverge from issues.jsonl)
- 2026-09-20 [ ] Give the leverage thesis site-facing copy in `phormasci.github.io` (mission "Knowledge Multiplier" or Trainee Program hero): "AI multiplies what you have; structure converts it into quality" — talleres principle #22 + teaching-topics §0 are the source; manual sync, no status fields cross
- 2026-09-29 [ ] rbenv shims broken for lefthook (`ruby: command not found` from shims while 2.7.8 exists) — fix shims or remove the ruby-syntax hook; it blocks pre-commit/pre-push in homebrew-charly + scoop-charly (worked around with `-c core.hooksPath=/dev/null`)
- 2026-10-01 [ ] **Disk cleanup: `/var/home` at 99%** (930G, was 100% mid-session — truncated genesis src/git_hooks.rs during rustfmt; repaired). Only genesis `target/` (11G) cleared so far. Find the big consumers (du on para/areas/dev, ~/.cache, docker/podman, old toolchains) and clear
- 2026-10-01 [x] pretender-mlw filed: bump tree-sitter-rust 0.23→0.24 — DONE 10-01 (PR #39, shipped in v0.8.0; impact was worse than noise: engine.rs early-return silently lost ALL metrics for such files)
- 2026-10-01 [ ] uarup/WhatsApp: pull crypt15 backup key from Drive appdata (non-E2E backups; WhatsApp-GD-Extractor w/ app password, or clean OAuth script w/ `drive.appdata` scope), then decrypt old `msgstore.db.crypt15` with wa-crypt-tools → deep history + call logs the API never served. Playbook: `borradores/machetes/whatsapp-crypt15-backup-extraction-no-root.org`
- 2026-10-01 [ ] uarup: ~1,511 media downloads unrecoverable (404 on server + absent from phone dump); only path is a future phone backup restore or per-chat export. Re-check after any full phone backup
- 2026-10-03 [x] charly-vibes/espectacular: add the `TAP_GITHUB_TOKEN` secret (GitHub repo variable) so the Release workflow can publish the homebrew tap + scoop bucket — skipped for 8 straight releases (0.5.0 → 0.9.2); then re-run the Publish job for any release needing backfill — DONE 10-09: PAT secret set in 7 repos + tap/scoop catch-up pushed (ah 0.10.0); espectacular-c8u closed
- 2026-10-06 [ ] charly-vibes/incitaciones: push commits d73df28, e9e74b3 + tag v0.12.0 (lane×complexity scheme, published to npm but repo commits local-only) — **awaiting authorization**
- 2026-10-06 [ ] coffee: add `glm` family mapping to `usage-tracker.py` `model_details()` (~:538) — 5-min ticket, makes the incumbent baseline visible in monthly reports
- 2026-10-06 [ ] Night-lane pilot: tRAGar + REPLy.jl + XAct.jl — curate `afk/s` + `afk/m` tickets, local `codex exec --worktree` + test gate, review diffs next morning with gpt-6.1-sol
- 2026-10-06 [ ] Testimonial.jl ↔ testaruda design session (merge-or-diverge decision; Astra candidate) + cositos-40e P2 into night queue
- 2026-10-06 [ ] evallerina: add CI (8 `no-gate` tickets waiting on it); reconcile tRAGar's `[A]/[B]/[C]/[E]` title prefixes with complexity labels
- 2026-10-09 [ ] espectacular: file ticket for `no-tests-ran` execution finding on lint/mismatched-id-is-reported (stale contract filter after rev-18 rekey; confirm with user first)
- 2026-10-09 [x] espectacular-c8u: homebrew tap fix — needs TAP_GITHUB_TOKEN PAT; release.yml tap-update step silently no-ops without it — DONE 10-09 (secret set, ah formula 0.6.0→0.10.0 pushed, ticket closed)
- 2026-10-09 [ ] Rotate the fine-grained TAP_GITHUB_TOKEN PAT (pasted in chat log 10-09) — regenerate at github.com/settings/personal-access-tokens and `gh secret set` in dulce-de-leche, pretender, testaruda, espectacular, specodelic, bajan, dont, vampiro, bichos, fotos, wai
- 2026-10-09 [ ] hardware: HDMI projector "no signal" on Framework HDMI Expansion Card — resolution unknown, user to check projector side (input source, HDMI Signal Format, reseat card); suspect stale 1920x1200 feed vs projector's 1920x1080 preferred. Journal log/2026/2026-10/2026-10-09.md has full diagnosis
- [ ] bogart: authorize commit+push of openspec corpus + design (17+ commits ahead of origin/main; full file list in log 2026-10-14 18:43)

## 2026-10-20
- [x] Push catitas main (7bb2ce2 + ~10 previos: crv.3 + catitas-26j artifact capture) — done 2026-11-10 session close: pushed through ad11a55 (sync-unrecoverable fix + synthesis/topics leftovers); 7bb2ce2 confirmed ancestor of origin/main. (19:00)
- [ ] Terminar issue-review Rule-of-5 del cluster capture/evidence (PASS 0 hecho: metadata.files faltante en 92v/5b3/wr3; 957 stale con site_api.py inexistente; STALE-TOUCHED z5f/v69/957) — pasadas 1-5 sin correr. (19:00)
- [ ] Limpiar worktree catitas-worktree-artifacts (`git worktree remove` + branch delete) tras push. (19:00)
- [ ] catitas gate pretender en worktrees: baseline `.pretender/` no se hereda — documentar o compartir baseline entre worktrees. (19:00)

## 2026-10-16
- [ ] Adopt or revert the chezmoi drift on `~/.wai/resources/patterns/orchestrator-subagents.md` (live file is newer — wai added resume-exception + no-blind-block rules; chezmoi wants to revert). Run `chezmoi add ~/.wai/resources/patterns/orchestrator-subagents.md` if live content wins. (16:59)
- [ ] Delete `/tmp/whisper-consolidate-backup` once pushed whisper consolidation feels stable. (16:59)
- [ ] turu doctor warning: 207 freeform lines in `~/.whisper/rules.md` — run `turu distill global` someday to bring it back to managed-entry format. (16:59)
- [ ] ryan: wire `catitas archive-sync` automation to commit through normal hooks (it bypasses lefthook; the pre-push range gate covers it at push, but normal-flow commits would close the gap). (18:02)
- [~] ryan: schedule monthly `just full-scan` (gitleaks full history, ~20 min) — mandatory before any repo visibility change (public/collaborators). (18:02)
- [~] 2026-10-19 pinky: decide untracked session dirs (`.agents/`, `.claude/`, `CLAUDE.md`, `.codex/`, `.cursor/`) — gitignore vs commit. (17:09)
- [ ] equivocadxs: sincronizar programa/cronograma.org con episodios reales (numeración y fechas stale; filas 9–12 en "(por anunciar)" ya salieron al aire)
- [ ] equivocadxs: decidir fecha canónica del episodio 08 (frontmatter 2026-10-08 vs audio 2026-10-15)
- [ ] wai upstream: `wai status` mutates the workspace (creates empty `.testaruda/` with zero-byte store.db via metrics plugin) — file/fix in charly-vibes/wai; bajan justfile works around it with a usable-store guard (bajan-nsh). (11:37)

## 2026-11-12
- [ ] wai upstream: pipeline template `tdd-ro5` ships a `release-docs-fresh` oracle that requires `Cargo.toml`/`CHANGELOG.md`/`docs/` — it fails on every non-Rust repo and blocks ship-close. Report to charly-vibes/wai (maybe auto-detect or ship the oracle disabled by default). (16:06)

## 2026-11-16
- [~] charly Rust CLI suite: 32 Hegel research/testing tickets created across 16 repos (research spike + blocked implementation per repo); `.beads/issues.jsonl` exported but uncommitted/unpushed — awaiting authorization. Start with `funkalization-0ur`. (18:44)

## 2026-11-21
- [ ] Memory-crash follow-up: wrap `catitas` invocations in `systemd-run --user --scope -p MemoryMax=8G` (catitas sync-log/index written 10:02 right after 49G python3 OOM kill at 10:00:45; dangling pre-kill sync run). Same for any manual `catitas analyze/trigger/download`. (13:02)
- [ ] Check stuck oh-my-posh processes: OOM dump showed 8 persistent `omp` procs at 200–400MB RSS — prompt renderers should exit. `ps aux | grep omp`; investigate nu prompt-hook if they accumulate. (13:02)
- [ ] rust-lld SIGBUS ×4 (Nov 15/18): watch `df -h /tmp` during debug builds — /tmp is 31G tmpfs; SIGBUS = mmap past EOF, likely tmpfs-full during linking. Consider capping debug parallelism or moving target tmpdir. (13:02)

## 2026-11-21 (tdd-ro5 enforcement / wai doctor check)
- [ ] Cut wai release with `319fc8d` (doctor check `tdd-ro5-gate`), then `ddl upgrade` on each machine; in pipeline repos run `wai doctor --fix` to install the gate rule. (13:20)
- [ ] charly/wai: declare the 4 `research-management/add-research-*` scenarios in `scripts/ah-undeclared.txt` with owning tickets — pre-commit `ddl-ah-check` is red at HEAD; `319fc8d` landed with `LEFTHOOK=0`. (13:20)
- [ ] charly/wai: stalled run `tdd-ro5-2026-11-21-way-testing-guide-hegel-pbt-bombadil-ui-pbt-kani` (1/9) — resume or `wai close --force`. (13:20)
- [ ] Decide: user-level `~/.omp/agent/rules/tdd-ro5-gate.md` for repos without wai (project copies shadow it by name; ~half of impl runs happen in non-wai repos). (13:20)
- [ ] wai ticket candidate: `ro5u-review` gate should require a review artifact to exist (currently vacuous when none recorded). (13:20)

## 2026-11-24 (tambor 0.2.0 release)
- [ ] Rotate/delete the stale npm token in `~/.npmrc` (E401 since 0.2.0 release; CI publishes via NPM_TOKEN secret now, local publish unnecessary). (20:46)
- [ ] lefthook pre-push lingers after all commands print ✓ (hook-sync against .beads/hooks?); concurrent sessions' pushes then hang each other — catherine session 2026-11-25, 5 stalls until window cleared

- [ ] Authorize push: at/vandelay (5 commits incl. a7d/941f4b1) + at/frontend (journey/beads commits) — both local-only; operator decision. (17:00)

## 2026-12-07 (pi4b setup)
- [ ] Router: DHCP reservations for pi3bp (192.168.18.185 — pi4b's fstab NFS mount depends on this IP) and pi4b (192.168.18.40). (12:19)
- [ ] Physical: ethernet cable to pi4b → ~5× NFS throughput (5.8 MB/s over WiFi today). (12:19)
- [ ] pi4b: optional `unattended-upgrades` for auto security patches; periodic `nix-collect-garbage -d` (store 2.1G, 19G free). (12:19)

## 2026-12-08 (immich)
- [ ] **Copy borg passphrase to password manager** — `ssh pi3bp 'cat ~/.borg-passphrase'`; the pi copy is the only one, and the Hetzner backup is unreadable without it. (14:34)
- [ ] Router: DHCP reservation for **jetson (192.168.18.42)** — the Immich phone-app URL and the pi3bp NFS export both depend on this IP (extends the 2026-12-07 pi4b-session reservation item). (14:34)
- [ ] Optional: jetson desktop off — `sudo systemctl set-default multi-user` + reboot gives Immich ~500MB more RAM on the 4GB Nano. (14:34)
- [ ] Optional: Tailscale on jetson for away-from-home phone access; sshd hardening (mirror pi4b's 50-disable-password.conf). (14:34)
- [ ] Optional: historic Google Photos library via takeout.google.com → Immich import. (14:34)
- [ ] **Chromatic desktop apps vs michael** — terminal palette can't reach truecolor/256 emitted by apps (ls, nushell, tabs). Decide: GNOME Accessibility grayscale filter (truecolor-proof, matches phone) vs per-app dechroma. (10:19)
- [ ] Optional: upstream nushell issue — themable error/diagnostic colors (miette hardcodes red/magenta in 0.117). (10:40)

## 2026-12-16 (tambor 0.2.1)
- [ ] dangerous-writing jam: drop its textarea-frame vendor patch (tambor-8xq7/av7k fixed via `overlayMetrics` in tambor 0.2.1). (21:21)
- [x] Stale wai pipeline runs cleaned: 11-24 run already gone from .wai/pipeline-runs/; 12-04 pairing run completed via its own protocol (wai add research SHIP + approve + next) on 2026-12-19. (00:20)

## 2026-12-19 (alfa web fetch)
- [ ] GH Actions billing: dist.yml rojo en cada push (spending limit / payment) — al resolverlo, `just deploy-micro` vuelve a bastar solo; mientras, deploy = artifact local + publish dist-main + deploy-micro (runbook alfa-micro-deploy.md §billing-deferral). (00:05)

## 2026-12-20 (Taller-de-Sasha — suscripción + correo)
- [ ] Testear desde el sitio real el formulario del boletín del blog (`/blog/` → "Cada post, por correo") — único flujo sin ejercitar de punta a punta por Sasha. (17:41)
- [ ] Trámite: archivar el change `identidad-visual-taller` cuando se cierre visualmente (mismo rito que `anotarse-con-registro`, archivado hoy). (17:41)
- [ ] Opcional: DMARC `_dmarc.saxa.xyz` con `rua=mailto:taller@saxa.xyz` para reportes de entrega (SPF+DKIM ya pasan, p=none activo). (17:41)

## 2026-12-21 (OOM forense + tmuxd)
- [ ] Verificar en el próximo login que `tmuxd.service` toma el server (cgroup propio): `systemctl --user status tmuxd` debe mostrar el proceso tmux bajo la unidad. (20:00)
- [ ] Opcional: capar heap por worker con `NODE_OPTIONS=--max-old-space-size=3072` en at/frontend (maxWorkers ya limitado a 4; esto sería segunda capa). (20:00)

## 2026-12-22 (tmux michael)
- [ ] Split colors-only para los overlays michael de nushell (`dot_config/nushell/michael-*.nu`): mismo patrón structure/palette que tmux — los .nu aún llevan behavior mezclado con colores. (10:12)

## 2026-12-22 (Taller de Sasha)
- [ ] Publicar `flyer/mensaje-linkedin.txt` en LinkedIn y mandar `flyer/mensaje-whatsapp.txt` con `flyer/flyer.png`; la inscripción cierra el 6 de enero. (23:24)

## 2026-12-23 (genesis fleet)
- [ ] `testaruda select --safe` no produce adapter evidence en diffs con renames/deletes de specs → pre-push exit 10 aun con suite verde; decidir: ingest pre-push o flag de bypass documentado (pasado en genesis archive push con --no-verify). (07:14)
- [ ] Deuda pretender de kaya: 39 findings known/baselined en full-tree gate; hygiene pass pendiente de decisión. (07:14)

## 2026-12-25 (fleet pi3b/pi4b)
- [ ] Instalar Tailscale en pi3b y borrar el nodo viejo `pi3bp` (offline) de la tailnet para liberar el nombre. (21:55)
- [ ] Cambiar el password temporal de `sasha@pi3bp` (`pi3b-bluefin-tmp1`). (21:55)
- [ ] Limpiar fstab de bluefin: líneas NFS viejas `192.168.18.185:/mnt/library/{Movies,Shows}` (ya no hay export activo; automount falla silencioso). (21:55)
- [ ] Test de playback en Jellyfin UI (episodio Madame Blanc S03E04 que daba fatal error). (21:55)
- [ ] Remover el relay socat legacy en pi4b:2222 si el path LAN directo queda como único acceso a pi3bp. (23:00)


## 2026-12-25 (alfa pasos 1–5)
- [ ] Probar en el grupo lo desplegado en `d40443c` (memoria, research, cancelar, gasto del mes, resumen) y pedir reinicio para verificar que gasto y pendientes sobreviven (bd `alfa-4osk`, `alfa-uvbg`). (22:18)
- [ ] `bd dolt push` en alfa: los cambios de tickets de hoy están solo en local. (22:18)

## 2026-12-27 (heaven v0.3.0)
- [ ] Instalar ddl 0.15.2 en esta máquina (es la versión locked del repo) para que `just ci` y el gate ddl-standard queden verdes localmente. (20:57)
- [ ] Decidir si se filean los ítems restantes de la matriz de la eval de heaven (4–8, 10–12, 14–22) o se dejan en el transcript de catitas. (20:57)

## 2026-12-26 (fleet standard gate)
- [ ] Enrolar los ~41 repos NO reubicados en ddl gates standard (misma receta, soporta ambos layouts) — pendiente aprobación HITL. (23:50)
- [ ] Ticket ddl-side: `ddl install` reporta "installed" sin actualizar store/shim cuando el lock sube de versión (bloqueó agentes y CI de runner fresco). (23:50)
- [ ] Ticket ddl-side: el env global siembra su lock desde pins embebidos de ddl (desfasan entre releases; runners/fixtures nuevos fallan con "locked version is missing"). (23:50)
- [ ] Ledger `charly-enj`: 18 candidatos a ticket esperando aprobación; hub sin remote (commits solo locales). (23:50)
- [ ] apocalipsis: archive the four applied openspec changes (human verb); wrangler deploy needs CF auth go. (22:38)
- [ ] pi3bp NFS: si reaparece EIO en remuxes grandes (soft mount over Wi-Fi), migrar a rsync-over-ssh o mover el tráfico de media fuera del Wi-Fi. (15:48)
- [ ] catherine: split add-diagram-surface draft's 4 over-long requirements (openspec validate red en main CI; el release gate salta validate a propósito). (18:04)
- [ ] catherine: decidir lefthook hooksPath — `lefthook install --force` en .beads/hooks o quitar una de las dos configs (pushes silenciosos no-op tras gates verdes; ver turu repo `toolchain-gates`). (18:04)

## 2026-12-31
- 2026-12-31 [ ] pescadolibro: `just simular bajar` when done with the simulation (containers on :3200/:3225/:54330 still up); close the stray Zen window with a draft to mesa@sim.local, safe to discard. (12:18)
- 2026-12-31 [ ] Replace the provider and service keys listed in today's dotfiles session; save the new ones from a normal terminal, never in an agent chat. (17:20)
- 2026-12-31 [ ] dotfiles: after a few days with `agent omp` / `agent pi`, decide on making them the default, then remove key exports from the shell configs (turu branch topic `resume-agent-secrets`). (17:20)
- 2026-12-31 [ ] GitHub: review and close the 7 secret alerts (arenero 4, sandbox_de_jupyter, kaya, khipu); they look like saved pages and test files. (17:20)
- 2026-12-31 [ ] dotfiles: go through the remaining cleanup and hardening items from today's session. (17:20)
