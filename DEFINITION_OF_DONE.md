# Definition of Done

A change is shippable only when every applicable item holds.

- **`tools/release-gate.sh` exits zero.** That is this list's first six
  items, in order and in one command: `lwpt format --check`, `lwpt
  build`, `lwpt test`, `lwpt agents --check`, `lwpt build --mode
  release`, and `knips probe` against the release binary — release turns
  on -O4's field reordering, which dev builds never exercise, and an
  alignment bug it exposed shipped crash-free in dev mode from the first
  on-device commit. Off a Mac, or without Screen Recording permission,
  `--no-probe` runs the four that do not need one.

  **The run leaves `build/knips` a release binary**; `lwpt build` puts
  the dev one back, and the script says so on the way out.

  The first four also run as the `pre-push` hook, which is installed by
  `lefthook install` and is the only code-gate automation this repository
  has — there is no CI service (docs/tooling.md); the weekly skills
  refresh workflow runs no gate.
- Platform-neutral code has co-located `*.Test.pas` coverage of its
  public surface.
- Darwin changes have passed the live verifier below.
- Anything that could not be verified on hardware is listed in the
  relevant `docs/spikes/` entry, not silently assumed.
- The affected `docs/` file is updated (one authoritative document per
  topic); new decisions get a new ADR, existing ADRs are not rewritten.
- No linker flags were added to the default build entry.
- `CHANGELOG.md` carries an entry for the change. It is **hand-maintained**
  — curated prose under `## [Unreleased]`, written for someone deciding
  whether they want the change, not a transcription of commit subjects.
  Nothing generates it: there was a `cliff.toml` here, carried in from
  lantaarn, naming that project and configured to overwrite this file
  from commit subjects. It has been deleted.

## Live verifier

knips's user records the screen on a Mac and plays the movie. The live
verifier does the same with the change: real screen content, the
release binary, a movie that plays. It runs on an Apple-silicon Mac
whose terminal holds the Screen Recording grant, in its logged-in
desktop session rather than over SSH, for every change to
Darwin code or to what `record`, `render`, `export`, the app or the MCP
server writes.

Before handoff, on the pull request's final head:

1. `tools/release-gate.sh` exits zero. Its summary line,
   `release-gate: all 6 gate(s) passed`, goes in the pull request with
   the head SHA it ran on. `--no-probe` does not stand in for it.
2. The release binary the gate left records through the changed path
   (the `record`, `render` or `export` command, the app or the MCP tool
   the change touches), and the movie plays in QuickTime Player. The
   pull request gives the command and the movie's pixel size, frame
   rate and duration as this reports them, next to the size, rate and
   duration that command should produce:

   ```sh
   ffprobe -v error -select_streams v:0 \
     -show_entries stream=width,height,avg_frame_rate:format=duration \
     -of default=noprint_wrappers=1 <movie>
   ```

After the merge, for a `merged` delivery: nothing deploys, and a
release is its own step ([docs/deployment.md](docs/deployment.md)), so
the delivered result is the merged revision. Run the same two steps on
the merge commit and compare the movie's figures with the ones in the
pull request. A change that touches neither Darwin code nor a movie
knips writes (documentation, skills, workflows) needs no recording:
confirm its text on `main` instead.
