# AGENTS.md

Guidance for coding agents (Codex, Claude Code, Cursor, …) working in
**Lemaitre**, the superproject of the LemaitreModels package family.

`AGENTS.md` is the canonical instruction file at every level of this family; the
`CLAUDE.md` beside each one only imports it (`@AGENTS.md`), because Claude Code reads
`CLAUDE.md` and not `AGENTS.md`. Edit `AGENTS.md`, never the stub. The files nest —
this one, then a leaf's, then the leaf's `paper/AGENTS.md` — and together they can
exceed an agent's instruction-file budget (Codex's `project_doc_max_bytes`), which
truncates silently: raise it rather than let the working-cadence rules fall off the end.

> Keep this file current: when you add a family member, change the namespace
> layout, change how the family is installed or run, or change the submodule
> cadence, update the relevant section before finishing.

## What this repo is

The **core**: it owns the `lemaitre` namespace root, ships one `__init__.py` and
nothing else, and has **no runtime dependencies** — so every sibling can depend
on it without inheriting a solver stack. Every domain repo is a git submodule
here. See `README.md` for the family table.

Per-model guidance lives in the leaf repos, not here. Read the leaf's `AGENTS.md`
before working inside it:

| leaf | guidance |
|---|---|
| `lemaitre.initial_data.conformally_flat_puncture` | `LM-initial-data/LMID-conformally-flat-puncture/AGENTS.md` |
| `lemaitre.initial_data.curved_puncture` | `LM-initial-data/LMID-curved-puncture/AGENTS.md` |
| `lemaitre.initial_data.radiative_puncture` | `LM-initial-data/LMID-radiative-puncture/AGENTS.md` |
| `lemaitre.initial_data.pm_history_puncture` | `LM-initial-data/LMID-pm-history-puncture/AGENTS.md` (not in the install loop below: it depends on the curved and radiative leaves, so install it after `LMID-radiative-puncture`, editable, compat, `--no-deps`) |
| `lemaitre.neural.puncture_field` | `LM-neural/LMN-puncture-field/AGENTS.md` |
| `lemaitre.codec.constraint_projection` | `LM-codec/LMCD-constraint-projection/AGENTS.md` |
| `lemaitre.causal.raytrace` | `LM-causal/LMC-raytrace/AGENTS.md` |

The umbrellas (`LM-initial-data`, `LM-inspiral`, `LM-neural`, `LM-codec`) ship only a namespace
`__init__.py`, and `LM-ringdown`, `LM-tensor`, `LM-observe` and `LM-causal` no umbrella code, so none of them
has a file of its own; this one covers them. `LM-observe`'s leaf is deliberately outside
the namespace: it uses only public waveform models and data and never imports `lemaitre`.
A repo that gains code gets an `AGENTS.md` and its `CLAUDE.md` stub in the same commit.

**Documentation** is on Read the Docs. This repo's `docs/` is the parent project, the family's
front page (`lemaitre.readthedocs.io`). Each released model is a subproject built from its own
repository's `docs/` and `.readthedocs.yaml` and versioned with its code
(`/projects/<repo-name-lowercase>/`). Read the Docs allows one level of subprojects, so every model
hangs directly under this one and the umbrellas have no project of their own. When a model is released, add
its row and toctree link to `docs/index.md`, and add it as a subproject in the parent's settings.
`docs/_static/` is a copy of LemaitreArtwork's `style/`; never edit it here.

## Ground rules (load-bearing)

- **Exactly one distribution owns each namespace level.** `lemaitre` belongs to
  this repo, `lemaitre.initial_data` to `LM-initial-data`, and each model
  owns only its own leaf package. A leaf must **not** ship
  `src/lemaitre/__init__.py` or `src/lemaitre/initial_data/__init__.py` — a copy
  would shadow the owner non-deterministically. Each leaf's
  `tests/test_self_containment.py` pins this; keep it passing.
- **Dependency direction is one-way and never inverted.**
  `lemaitre.initial_data.curved_puncture` depends on
  `lemaitre.initial_data.conformally_flat_puncture` (it reuses the ABT chart,
  the Newton–Krylov solver and the ROM). Nothing in the conformally-flat package
  may import the curved one.
- **Editable installs need `editable_mode=compat`.** setuptools' modern editable
  mode installs each distribution behind a meta-path finder, and `PathFinder`
  runs *before* those, so the leaves' bare `lemaitre/initial_data/` directories
  win as PEP 420 namespace portions and the umbrella's real `__init__.py` is
  never loaded. Direct imports still work; lazy attribute access does not. The
  leaf guards print this as `INSTALL_HINT` when they catch it.
- **Tests live in the leaves.** Run `pytest -q` inside the repo you changed, not
  from here.

## Environment and commands

**Give the family a dedicated environment.** One Python ≥ 3.10 environment holding
the solver stack (`jax`, `numpy`, `scipy`, `matplotlib`) plus `pytest` and `mpmath`,
with all eight distributions installed editable as below. Do **not** share it with an
unrelated project: distribution names normalise, so a name collision silently
replaces a family member rather than erroring — the PARASOL note below is that
mistake, already made once. And do not expect a bare `PATH` to work: a stock macOS
`/usr/bin/python3` is 3.9, below every `requires-python = ">=3.10"` here, so an
un-activated shell cannot run any of this.

Non-interactive shells (agents, hooks, `sbatch`) cannot rely on `activate` — it is a
shell function. Address the environment's interpreter by absolute path instead:

```bash
"$CONDA_PREFIX/bin/python" -m pytest -q          # inside an activated env
/path/to/envs/<your-env>/bin/python -m pytest -q # from anywhere
```

**Which clone is on the path matters more than it looks.** If two clones of this
superproject exist on one machine, `pkgutil.extend_path` merges both into one
`lemaitre` package, so a suite run in clone A can import its package from clone B
and pass without ever executing the source you edited. Before trusting a result,
check `python -c "import lemaitre; print(lemaitre.__file__)"` points where you
expect — and install the whole family from one clone.

**Install: all ten distributions, editable, in dependency order.**

```bash
for d in . LM-initial-data \
         LM-initial-data/LMID-conformally-flat-puncture \
         LM-initial-data/LMID-curved-puncture \
         LM-initial-data/LMID-radiative-puncture \
         LM-inspiral \
         LM-neural \
         LM-neural/LMN-puncture-field \
         LM-codec \
         LM-codec/LMCD-constraint-projection ; do
  python -m pip install -e "$d" --config-settings editable_mode=compat --no-deps
done
```

`LMID-radiative-puncture` comes after `LMID-curved-puncture` because it depends on
it. It lived in `LM-inspiral` as `LMI-radiative-puncture` until 2026-10-12; that
umbrella now has no leaf and needs only the core. `LM-ringdown` still ships no
`pyproject.toml`, so it is not in the list.

`editable_mode=compat` is the ground rule above — without it the namespace
silently degrades. `--no-deps` and the **order** go together, and the reason is
the opposite of the obvious one: `lemaitre` and `LM-initial-data` **are** on PyPI
(both 0.1.0, ours, checked 2026-08-23), so without `--no-deps` pip *succeeds* in
resolving the two namespace parents from the index instead of your checkout — and
you then test a published parent against a local child, with nothing to tell you.
The other six distributions are not published, so for those pip would merely
fail. Each must also already be installed before its dependents, hence the
order. The solver stack (`jax`, `numpy`, `scipy`, `matplotlib`) comes from the
env, not from these installs. Verify with the thing the leaf guards check — lazy
attribute access through *both* namespace levels:

```bash
python -c "import lemaitre as lm; lm.initial_data.curved_puncture.operators; print('OK')"
```

`LM-neural` and its leaf come last and are independent of the other two domains:
the leaf needs only the core and its umbrella, but it brings a training stack
(`flax`, `optax`, `h5py`, `hdf5plugin`, `yt`, …) that no other member uses — see its
`pyproject.toml`.

**Running the suites.** All four leaves ship tests; the core and the umbrellas have
none, so a bare `pytest` there collects nothing and that is not a failure. The two
initial-data suites are the long ones:

```bash
caffeinate -i pytest -q       # in LMID-conformally-flat-puncture: 693 tests collected
caffeinate -i pytest -q       # in LMID-curved-puncture: 244 tests collected
caffeinate -i pytest -s -q tests/test_stage0.py   # -s: the gates print every measured number
```

Both full suites run for **tens of minutes** — start them in the background and
do other work rather than blocking, and do **not** pipe them through `tail` or
`head`: that buffers everything until pytest exits, so a run in progress is
indistinguishable from a hung one.

**Every suite has the same tiers, as Makefile targets** (since 2026-10-17):

| target | runs | when |
|---|---|---|
| `make fast` | the structural guards | seconds; after any install or namespace change |
| `make dev` | quick-tier tests whose executed lines changed (`pytest-testmon`) | the edit loop |
| `make test-quick` | `--tier quick`, 4 workers | before asking for review |
| `make test` | everything, 4 workers (`pytest-xdist`, `--dist loadfile`) | **before every commit** |
| `make test-serial` | everything in one process, `-s` | when the printed numbers are the point |
| `make durations` | everything, re-recording `tests/durations.json` | after adding tests; commit the file |

`--tier quick` drops tests marked `slow` **and** tests recorded slower than 60 s in
`tests/durations.json`, keeps any marked `essential`, and keeps a test that has not
been measured yet. It is implemented by `tests/pytest_tiers.py`, which is
**byte-identical in every suite** — change all copies together, never one. Every run
prints a tier line, and a quick-tier run over its 600 s budget prints a warning:
that is the signal to `make durations`, not to raise the budget. Do not mark a gate
`slow` to speed up your loop — mark it `essential` if it must stay in every tier.

`make dev` and `make test-quick` are development tools. `pytest-testmon` cannot see
data files, committed artifacts or edits in a sibling leaf, and the quick tier skips
gates by design, so neither replaces `make test` before a commit. Parallel runs
swallow `-s` output; use `make test-serial` (or `NPROC=1`) to read what a gate measured.

For a quick check that an install or a namespace change is sound,
`tests/test_self_containment.py` alone takes under two seconds — 189 tests in the
conformally-flat leaf, 48 in the curved one (2026-10-06). Run it inside **one leaf at a
time**: the two files share a basename, so pytest refuses to collect both in a
single invocation (`import file mismatch`). That is the concrete reason for the
"tests live in the leaves" ground rule above.

The gate tests are written to *print* what they measured, so run them with `-s`
whenever the number, not just the pass, is the point.

**The umbrella's name collides with a retired distribution — do not reinstall
it.** `LM-initial-data` is *also* the name of the pre-migration PARASOL package
under `BBHFM/LemaitreModels/LM-initial-data`, which owns the unrelated
`lm.initial_data` root. Both normalise to the same
`lm_initial_data-0.1.0.dist-info`, and two distributions cannot share a name in
one environment, so installing the umbrella silently replaces it. PARASOL has
therefore been **uninstalled** from the BBHFM env: `import lm` now raises
`ModuleNotFoundError`, and since every `lm.initial_data` consumer lived inside
that package's own tests and paper scripts, nothing else lost anything. Its
source tree is untouched — `pip uninstall` on an editable install removes only
the dist-info and the path hook — so use a *separate* env if you ever need
PARASOL again.

**After renaming a distribution, delete the old `.egg-info` by hand.**
Uninstalling the old name is not sufficient. setuptools leaves the old-name
`src/lemaitre_initial_data.egg-info` beside the newly built
`src/LM_initial_data.egg-info`, and `editable_mode=compat` puts `src/` on
`sys.path` — so `importlib.metadata` reads egg-info out of the *source tree* and
`pip list` resurrects the phantom on the very next install, with an empty
location column. The directories are gitignored and never tracked, so removing
one is safe. This lists what the interpreter actually believes is installed,
source-tree egg-info included, which `pip show` will not tell you — filter on the
distribution *name*, never on the path, or every entry under `Lemaitre/` matches
and the `site-packages` ones appear to be missing:

```bash
python -c "
from importlib.metadata import distributions
for d in sorted(distributions(), key=lambda d: ((d.metadata['Name'] or '').lower(), str(d._path))):
    n = d.metadata['Name'] or ''
    if n.lower().startswith(('lemaitre','lm-','lm_','lmid')): print(f'{n:32s} {d.version}  {d._path}')"
```

Expect **two lines per installed distribution** — one `.dist-info` in
`site-packages` and one `.egg-info` in the source tree, since
`editable_mode=compat` puts every `src/` on `sys.path`. Both entries per name are
normal, so the install list above should give **eight names, sixteen lines**
(checked 2026-10-06). A short tally means a leaf added after the environment was
built was skipped — the `LM-neural` pair arrived in September, and
`LMID-radiative-puncture` is the 2026-10-12 rename of `LMI-radiative-puncture`
(uninstall the old name); re-run the install loop.

The phantom's signature is different, and independent of the tally: an **extra**
name whose *only* entry is a source-tree egg-info, with no `site-packages`
dist-info to match it.

## Working across the submodules

The ordering rule is **asymmetric**, and it is the whole discipline.

**Committing and pushing: innermost → outermost.** Push a leaf *before*
committing the pointer that names it. A superproject commit that records a SHA
nobody can fetch breaks the clone for everyone but you.

```bash
# 1. the leaf
git -C LM-initial-data/LMID-curved-puncture commit -m "..."
git -C LM-initial-data/LMID-curved-puncture push origin main
# 2. the umbrella records the new pointer
git -C LM-initial-data add LMID-curved-puncture
git -C LM-initial-data commit -m "Advance the curved-puncture submodule to ..."
git -C LM-initial-data push origin main
# 3. the superproject records the umbrella
git add LM-initial-data && git commit -m "Advance the initial-data umbrella to ..."
git push origin main
```

**Pulling: outermost → innermost.** The superproject tells the submodules where
to go, never the reverse.

```bash
git pull && git submodule update --init --recursive
```

**A submodule commit is not a change until its parent records it.** After any
leaf work, the pointer must be staged in *every* parent up the chain or the work
is invisible to a fresh clone. The check, from the root:

```bash
git submodule status --recursive     # a leading '+' means the parent's pointer is stale
```

**Pointer-bump commit messages must say what moved and why** — `old -> new` plus
a line of content. That message is the only thing a reader of the superproject
history sees; "update submodule" tells them nothing.

**Prefer `git -C <path>` over `cd`.** The shell's working directory persists
between commands, and a failed `cd` in a `cd X && git ...` chain silently runs
git in the wrong repo.

Recommended local config — the first line is the one that matters, because it
makes git *refuse* the innermost/outermost mistake instead of relying on
discipline:

```bash
git config push.recurseSubmodules on-demand   # or 'check' to refuse rather than auto-push
git config submodule.recurse true             # pull/checkout/switch recurse
git config status.submoduleSummary true       # `git status` says which submodule moved
git config diff.submodule log                 # pointer diffs render as commit subjects
```

A leaf's `main` can also advance without any parent noticing. To spot leaves
that have drifted ahead of the recorded pointer:

```bash
git submodule foreach --recursive 'git fetch -q && git status -sb | head -1'
```

## Working cadence

Report-then-wait at milestone boundaries: keep each committed unit
independently tested, run the affected leaf's suite after significant changes,
then propose a commit message and **wait for the user before committing**.
`caffeinate -i` any local run longer than a few seconds, and state an ETA before
anything over ~30 s.
