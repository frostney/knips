# Definition of Done

A change is shippable only when every applicable item holds.

- **`tools/release-gate.sh` exits zero.** That is this list's first six
  items, in order and in one command: `lwpt format --check`, `lwpt
  build`, `lwpt test`, `lwpt agents --check`, `lwpt build --mode
  release`, and `knips probe` against the release binary — release turns
  on -O4's field reordering, which dev builds never exercise, and an
  alignment bug it exposed shipped crash-free in dev mode from the first
  on-device commit. Off a Mac, or without Screen Recording permission,
  `--no-probe` runs the four that do not need one; that is enough only
  for a change outside the live verifier's scope (below).

  **The run leaves `build/knips` a release binary**; `lwpt build` puts
  the dev one back, and the script says so on the way out.

  The first four also run as the `pre-push` hook, which is installed by
  `lefthook install` and is the only code-gate automation this repository
  has — there is no CI service (docs/tooling.md); the weekly skills
  refresh workflow runs no gate.
- Platform-neutral code has co-located `*.Test.pas` coverage of its
  public surface.
- A change in the live verifier's scope (below) has passed it.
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
release binary, output that plays.

**Scope:** every change to what is compiled into or bundled with the
macOS `knips` and `Knips.app`: `source/` (apart from `*.Test.pas` and
`source/capture-linux/`), `.lwpt/modules/`, `lwpt.toml`, `lwpt.lock` and
`tools/make-app.sh`. Any other change (documentation, tests, skills,
workflows, the Linux and Windows spikes) is out of scope.

**Where:** an Apple-silicon Mac, in its logged-in desktop session
rather than over SSH. The process that launches knips holds the Screen
Recording grant: the terminal for the CLI, the MCP client for the MCP
server, `build/Knips.app` for the app.

Before handoff, on the pull request's final head:

1. `tools/release-gate.sh` exits zero. Its summary line,
   `release-gate: all 6 gate(s) passed`, goes in the pull request with
   the head SHA it ran on. `--no-probe` does not stand in for it.
2. The release binary the gate left runs the changed path, and the pull
   request gives each command and what the checks below found:
   - `record`: a take through the changed options. It plays in
     QuickTime Player.
   - `render` or `export`: run on a take the same binary recorded. An
     MP4 plays in QuickTime Player; a GIF or APNG animates in a
     browser.
   - The app: through `build/Knips.app`, wrapped by
     `tools/make-app.sh` (the camera needs the bundle).
   - The MCP server: through an MCP client, the tool calls the change
     touches.
   - A path that writes no movie (`displays`, `windows`, `probe`): its
     output for the changed case.
3. Each movie matches what knips said it wrote. `ffprobe` (FFmpeg)
   reads the file:

   ```sh
   ffprobe -v error -select_streams v:0 \
     -show_entries stream=width,height,avg_frame_rate,duration \
     -of default=noprint_wrappers=1 <movie>
   ```

   It passes when:
   - **Size:** the width and height equal the `WxH` on the command's
     summary line (`wrote <movie>: WxH, …`). A line that gives none (a
     trim, a render with nothing to apply, a `recovered` take) takes the
     size of the take the movie came from; a movie the app wrote takes
     the size `record` prints for the same region and scale.
   - **Duration:** it is within 0.1 s plus one frame interval of the
     summary line's duration; for a trim, of its end minus its start; for
     a copied render, of the source take's; for a recovered take, of the
     `recovered` line's. An APNG reports `duration=N/A`, so its duration
     is not checked.
   - **Rate:** `avg_frame_rate` is not above the rate the take was
     recorded at (`record`'s `--fps`, 30 by default, which the take's
     sidecar header also gives), and for a GIF or APNG `export` not above
     its `--fps`, 20 by default.

After the merge, for a `merged` delivery: nothing deploys, and a
release is its own step ([docs/deployment.md](docs/deployment.md)), so
the delivered result is the merged revision. Run the same steps on the
merge commit; they pass by the same rules, and a movie made by the same
command has the same size as the one in the pull request. A change out
of scope needs no run: confirm its text on `main` instead.
