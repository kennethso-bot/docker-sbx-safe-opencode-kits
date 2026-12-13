# GitHub

## Network policy

The default network policy only allows access to a single GitHub account's repositories.
The GraphQL API is denied outright: it names the user and repository in the POST payload,
which no path bound can filter. `objects.githubusercontent.com` (release-asset signed URLs can't be path-scoped),
`gist.githubusercontent.com`, `codeload.github.com`, and SSH (`github.com:22`) are also intentionally blocked.

## Alternatives to GraphQL

Some GitHub CLI commands, such as `gh issue list` and `gh pr edit`, use GraphQL and may fail when the sandbox blocks that endpoint. Use `gh api` with the repository-scoped REST endpoints below for the corresponding operations. GitHub token permissions and repository rules still apply.

### Known Fallback Patterns

#### Setup

Set `OWNER` to the repository owner permitted by the sandbox, not necessarily the authenticated user. `gh api /user --jq '.login'` returns the authenticated user's login; use it as `OWNER` only if that user owns the repository and matches the sandbox configuration.

```bash
OWNER=your-github-account
REPO=my-app
```

`gh api` defaults to GET. Adding `-f`, `-F`, or `--input` defaults the request to POST unless you specify `-X`. Use `-f` for strings, `-F` for typed values or file input, and repeated quoted `'key[]=value'` arguments for arrays. See the [`gh api` manual](https://cli.github.com/manual/gh_api).

`--paginate` follows GitHub's `Link` headers; it does not require access to `/rate_limit`. A next-page URL can use `/repositories/<id>/...` instead of `/repos/<owner>/<repo>/...`, so a sandbox that permits only the latter may block subsequent pages. See [GitHub REST pagination](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api).

#### Show issues

##### Open issues

The repository issues endpoint includes pull requests. Filter them out using the `pull_request` field.

```bash
gh api "repos/$OWNER/$REPO/issues?state=open&per_page=100" --paginate \
  --jq '.[] | select(.pull_request == null) | {number, title, labels: [.labels[].name]}'
```

##### One issue and its comments

```bash
gh api "repos/$OWNER/$REPO/issues/42"

gh api "repos/$OWNER/$REPO/issues/42/comments?per_page=100" --paginate \
  --jq '.[] | "@\(.user.login): \(.body)"'
```

##### Repository labels and open backlog issues

```bash
gh api "repos/$OWNER/$REPO/labels?per_page=100" --paginate \
  --jq '.[].name'

gh api "repos/$OWNER/$REPO/issues?labels=backlog&state=open&per_page=100" --paginate \
  --jq '.[] | select(.pull_request == null) | .number'
```

#### Update issues

##### Create an issue with labels and an assignee

Use the `labels[]` and `assignees[]` request fields. Replace `octocat` with an eligible assignee.

```bash
gh api "repos/$OWNER/$REPO/issues" \
  -f title="Flaky checkout test" \
  -f body="Fails about 1 in 10 times on CI." \
  -f 'labels[]=bug' \
  -f 'assignees[]=octocat'
```

##### Retitle and close an issue

```bash
gh api -X PATCH "repos/$OWNER/$REPO/issues/42" \
  -f title="Flaky checkout test (fixed in 1.4)" \
  -f state=closed \
  -f state_reason=completed
```

##### Replace all labels on an issue

PUT replaces the entire label set. Include every label you want to keep.

```bash
gh api -X PUT "repos/$OWNER/$REPO/issues/42/labels" \
  -f 'labels[]=bug' \
  -f 'labels[]=wontfix'
```

##### Post a multiline comment

`-F body=@-` reads the comment text from stdin and JSON-encodes it as the `body` field. Use `--input -` instead only when stdin contains the complete JSON request body.

```bash
gh api "repos/$OWNER/$REPO/issues/42/comments" -F body=@- <<'EOF'
Reproduced with the steps above.

Root cause: a stale lock file.
EOF
```

##### Lock an issue as resolved

Locking restricts conversation; it does not close the issue.

```bash
gh api -X PUT "repos/$OWNER/$REPO/issues/42/lock" \
  -f lock_reason=resolved
```

#### Show pull requests

##### Open pull requests

```bash
gh api "repos/$OWNER/$REPO/pulls?state=open&per_page=100" --paginate \
  --jq '.[] | {number, title, head: .head.ref, draft}'
```

##### One pull request, its reviews, and its comments

```bash
gh api "repos/$OWNER/$REPO/pulls/7"

# Submitted reviews and their summaries
gh api "repos/$OWNER/$REPO/pulls/7/reviews?per_page=100" --paginate \
  --jq '.[] | {user: .user.login, state, body}'

# Inline code review comments
gh api "repos/$OWNER/$REPO/pulls/7/comments?per_page=100" --paginate \
  --jq '.[] | "\(.path):\(.line // .original_line // "?") @\(.user.login): \(.body)"'

# General PR conversation comments
gh api "repos/$OWNER/$REPO/issues/7/comments?per_page=100" --paginate \
  --jq '.[] | "@\(.user.login): \(.body)"'
```

##### Changed files and raw diff

```bash
gh api "repos/$OWNER/$REPO/pulls/7/files?per_page=100" --paginate \
  --jq '.[] | "\(.status) \(.filename) (+\(.additions)/-\(.deletions))"'

gh api "repos/$OWNER/$REPO/pulls/7" \
  -H 'Accept: application/vnd.github.diff'
```

##### Check runs and commit statuses

Capture the PR head SHA before inspecting CI, and keep that same SHA if you intend to merge the inspected commit. Check runs and traditional commit statuses are separate; neither response alone establishes that all merge requirements are met.

```bash
SHA=$(gh api "repos/$OWNER/$REPO/pulls/7" --jq '.head.sha') &&
  gh api "repos/$OWNER/$REPO/commits/$SHA/check-runs?per_page=100" --paginate \
    --jq '.check_runs[] | {name, status, conclusion}' &&
  gh api "repos/$OWNER/$REPO/commits/$SHA/status" \
    --jq '{state, total_count}'
```

#### Update pull requests

##### Open a pull request from a pushed branch

This example assumes the head branch is in the same repository.

```bash
gh api "repos/$OWNER/$REPO/pulls" \
  -f title="Fix flaky checkout" \
  -f head=fix/checkout-lock \
  -f base=main \
  -f body="Closes #42. Removes the stale lock before checkout."
```

##### Convert an existing issue into a pull request

This is an alternative to opening a new PR for the same branches, not a follow-up step. Use `-F` so the issue number is sent as an integer.

```bash
gh api "repos/$OWNER/$REPO/pulls" \
  -F issue=42 \
  -f head=fix/checkout-lock \
  -f base=main
```

##### Edit a pull request's title and body

```bash
gh api -X PATCH "repos/$OWNER/$REPO/pulls/7" \
  -f title="Fix flaky checkout (v2)" \
  -f body="Updated implementation. Closes #42."
```

##### Request a reviewer or submit a review requesting changes

Replace `octocat` with an eligible reviewer. The second command submits a review as the authenticated user; a PR author cannot request changes on their own PR.

```bash
gh api -X POST "repos/$OWNER/$REPO/pulls/7/requested_reviewers" \
  -f 'reviewers[]=octocat'

gh api "repos/$OWNER/$REPO/pulls/7/reviews" \
  -f event=REQUEST_CHANGES \
  -f body="Please rebase onto main."
```

##### Squash-merge only the inspected commit

After verifying CI for the SHA captured above, reuse that SHA rather than fetching the current head again. GitHub rejects the merge if the PR head no longer matches it. Repository merge rules still apply.

```bash
gh api -X PUT "repos/$OWNER/$REPO/pulls/7/merge" \
  -f "sha=${SHA:?Capture and inspect the PR head SHA first}" \
  -f merge_method=squash \
  -f commit_title="Fix flaky checkout (#7)"
```

## Git Authentication

The sandbox proxy handles GitHub authentication automatically by injecting credentials for HTTPS
Git operations. You do **not** need to run `gh auth login` or configure Git credentials inside the
sandbox — the proxy takes care of it transparently.

**Important**: `gh auth status` will show "not logged in" inside the sandbox. This is expected and
does **not** mean Git operations will fail. The proxy injects credentials at the network level,
independently of the `gh` CLI auth state.

**Do NOT tell the user to push from their local terminal.** Git push should work directly from
inside the sandbox when credentials are properly configured.

### If `git push` fails with authentication errors

If `git push` fails with `fatal: could not read Username for 'https://github.com'`, it means the
user has not yet configured a GitHub token as a sandbox secret on the host. Tell the user to run
the following command on their host:

For an existing sandbox (takes effect immediately):
```bash
sbx secret set github --sandbox <sandbox-name> -t "$(gh auth token)"
```

Or globally for all future sandboxes (requires sandbox recreate):
```bash
sbx secret set github -t "$(gh auth token)"
```

**Finding the sandbox name**: substitute `<sandbox-name>` with the value of `$SANDBOX_NAME`
inside the sandbox (also available as `hostname`, or as the deprecated `$SANDBOX_VM_ID`). Do
**not** guess from the current branch, worktree path, or working directory — those are unrelated
to the sandbox name and a wrong name will silently set a secret on a non-existent sandbox.

### Pushing to GitHub and opening a PR

Push and open pull requests **directly from inside the sandbox** — this is the expected,
authorized workflow. Do not ask the user to push from their host terminal.

Supported non-local fetch remotes from the host's Git config are available in the sandbox under
the **same name** (`origin`, `upstream`, a `fork`, …), with embedded credentials removed. Local,
push-only, helper-backed, custom-transport, and ambiguous remotes are not copied. Check
`git remote -v` before relying on a host remote. The normal Git flow works as-is in both
workspace modes:

```bash
git remote -v                       # list the remotes carried over from the host
git checkout -b <branch>            # if you are not already on a dedicated working branch
git add -A && git commit -m "…"
git push -u origin <branch>         # or any other mirrored remote the user names
# refer to the examples above for creating PR with gh api
```

If `origin` points at the canonical organization repository rather than your fork, push to the
fork remote instead and open the PR across forks:

```bash
git push -u <fork-remote> <branch>
# refer to the examples above for creating PR with gh api
```