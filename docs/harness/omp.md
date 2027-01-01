# pstack in OMP

Use this guide to read pstack's Cursor instructions in oh-my-pi (OMP). Check the tools and agent names available in the current session. A skill can request an action, but it cannot grant permission or enable a tool.

## Skills and playbooks

For `/poteto-mode`, use `read` with `path: "skill://poteto-mode"`. For another skill, use `skill://<name>` with its registered name. Installations can flatten or rename skill directories, so `../<name>/SKILL.md` may point nowhere.

Read `skill://poteto-mode/worker.md` for worker instructions and `skill://poteto-mode/playbooks/opening-a-pr.md` for the PR playbook. For other playbooks, replace `opening-a-pr.md` with the playbook filename. If the skill is not registered, use its known path in a local checkout, such as `skills/poteto-mode/SKILL.md`.

## Tools

| Cursor | OMP |
| --- | --- |
| `Task` | `task` takes shared `context` and a `tasks` array. See [Delegation](#delegation). |
| `AskQuestion` | `ask` takes `html` with one `<form>` and named controls. Use it only for a decision the user must make. If unavailable, give numbered choices in chat. |
| `TodoWrite` | `todo` |
| `Read`, `Edit`, `Write` | `read` for files and internal URLs, `edit` for targeted changes, `write` for new files or full replacements. |
| `Grep`, `Glob`, `Shell` | `grep` for content, `glob` for paths, `bash` for commands. Use `pty: true` for an interactive terminal. |

## Delegation

Delegate only when the user and local rules allow it. If `task` is unavailable or delegation is out of scope, do the allowed steps yourself in sequence.

Put one brief in each `tasks` entry. Start its `task` string by telling the worker to read `worker.md` before anything else. Use the absolute file path that OMP shows when you read `skill://poteto-mode/worker.md`, not the URI. For a `poteto-agent` brief, also direct the worker to read `SKILL.md` in full by its absolute path in the same directory.

Then give the goal, allowed files, constraints, and acceptance criteria. Use `solutionSpace` to describe which decisions remain open.

Set `agent` on the entry only if OMP lists that role. Do not assume `poteto-agent` or `comment-sicko` is installed. For the general fallback, omit `agent` and describe the role in the brief. A read-only instruction is not a sandbox. If the task requires enforced isolation, use a role that provides it or report the limitation.

Use only parameters supported by the current OMP tool schema. `task` returns IDs immediately and delivers results later. Use `wait` only when blocked on outstanding work. Check the results before reporting success.

## Models

Follow the user's explicit model and reasoning choices first. If `~/.agents/pstack-models.md` exists, treat its role settings as preferences. No configuration change is required.

When needed, run `omp models --json` and check each candidate's `selector` and any `thinking` levels in `models`. A request for `high` means exactly `high`, not the highest level. `provider` identifies the access service, not necessarily the model vendor or family. The catalog does not rank models, grant permission, or guarantee worker access. Neither version nor context window tells you which model is strongest.

Where authorized, use the current `task` schema, existing roles, or user-designated model routes. Do not assume each entry accepts `model` or `effort`. Verify the model and reasoning level each worker actually used. Report mismatches or unknowns. Never silently substitute the parent model or claim a multi-vendor review without verifying distinct vendors.

## Transcripts

For session pickup, `session://` lists recent sessions for the project. Read `session://<id>` for a saved session or `history://<id>` for an agent transcript. Check that the ID belongs to the active workspace before opening it. If you cannot establish that, skip the transcript. Read only the turns the task needs, for example `session://<id>?turns=-5`. Do not share secrets or read other projects' sessions.
