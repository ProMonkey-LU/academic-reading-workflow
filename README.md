# Academic Reading Workflow for Codex

Personal Codex skills for literature discovery, paper analysis, Zotero-to-Obsidian archiving, local note retrieval, and academic writing coordination.

## Architecture

- `skills/`: personal skills maintained in this repository (including `research-innovation` for cross-disciplinary topic selection and novelty auditing).
- `vendor/nature-skills/`: upstream Nature Skills Git submodule; do not edit it locally.
- `vendor/obsidian-skills/`: upstream Obsidian format skills Git submodule; do not edit it locally.
- `local-vendor/`: untracked local snapshots of source-specific third-party skills such as CNKI.
- `catalog/skills.yaml`: inventory, ownership, trigger boundaries, and activation status.
- `config/active-skills.txt`: default macOS/Linux activation profile.
- `config/active-skills.windows.txt`: reduced Windows activation profile.
- `config/active-skills.windows-personal.txt`: personal-only Windows profile for machines where Nature Skills already exist.
- `scripts/skills.sh`: installation, verification, update, and activation commands.
- `scripts/skills.ps1`: Windows PowerShell equivalent using directory junctions.

Read [docs/workflows.md](docs/workflows.md) for the workflow and trigger map.
Read [docs/windows-migration.md](docs/windows-migration.md) before moving the workflow to Windows.

## `research-innovation` (Standalone Skill)

[`skills/research-innovation/SKILL.md`](skills/research-innovation/SKILL.md) provides a cross-disciplinary, six-step workflow for research topic evaluation and novelty auditing across Obsidian notes, Zotero libraries, public literature search, and optional project code/data:

1. Build a merged evidence matrix (distinguishing personal hypotheses, clippings, and paper claims, with reading depth and evidence grades).
2. Identify real cross-paper disagreements and filter out pseudo-gaps.
3. State phenomena factually and propose competing explanations with distinguishable predictions.
4. Require three checks for cross-domain method transfer and design a minimal validation plan.
5. Run four-element decomposition and four-group bilingual novelty checks to surface the strongest counter-evidence.
6. Converge to at most three candidates (allowing zero) with six-dimension scoring and explicit stop conditions.

### Quick install for `research-innovation`

- **Single-skill install (Codex / Gemini CLI)**: copy `skills/research-innovation/SKILL.md` to `~/.agents/skills/research-innovation/SKILL.md` (or `~/.gemini/skills/research-innovation/SKILL.md` for Gemini CLI), start a new conversation, and invoke `$research-innovation` (or verify via `/skills list`).
- **Gemini Web**: open `gemini.google.com` → `Customize` → `Skills` → `Create`, upload [`skills/research-innovation/SKILL.md`](skills/research-innovation/SKILL.md) (or paste its instructions manually).
- **Full repository setup**: follow [Initial setup](#initial-setup) below.

## Initial setup

Clone with submodules:

```bash
git clone --recurse-submodules https://github.com/ProMonkey-LU/academic-reading-workflow.git
cd academic-reading-workflow
```

If local CNKI snapshots are available from an older CC Switch installation, place them under `local-vendor/` using their existing directory names. This directory is intentionally excluded from GitHub.

Install the active set into Codex:

```bash
./scripts/skills.sh install
./scripts/skills.sh check
```

Start a new Codex task after installation so the refreshed skill catalog is loaded.

## Management

```bash
./scripts/skills.sh list
./scripts/skills.sh install
./scripts/skills.sh check
./scripts/skills.sh update-nature
./scripts/skills.sh update-obsidian
./scripts/skills.sh enable nature-paper-to-patent
./scripts/skills.sh disable nature-paper-to-patent
```

`update-nature` fast-forwards the Nature Skills submodule and leaves its new commit visible in the parent repository for review and commit.

## Local configuration

Copy `config/research-interests.example.yaml` into the Obsidian vault location expected by the personal workflow:

```text
$OBSIDIAN_VAULT_PATH/99_System/Config/research_interests.yaml
```

Keep real research preferences and credentials local. The workflow remains functional without API keys through OpenAlex basic search and arXiv; Semantic Scholar's shared anonymous pool may throttle requests. For higher limits and reliable Semantic Scholar access, set optional credentials through `OPENALEX_API_KEY` and `SEMANTIC_SCHOLAR_API_KEY`; never write them into YAML or commit them.

Run `python scripts/skill_doctor.py` to check Python packages, environment variables, ripgrep, the vault profile, and the local Zotero fallback without modifying either application.
