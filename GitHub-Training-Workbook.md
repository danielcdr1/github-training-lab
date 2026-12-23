# GitHub training workbook

Build and maintain one practice repository, `github-training-lab`, from its first README through a release and rollback. You’ll use the GitHub website first, add local Git in Module 2, and introduce a tiny Python program only when you need something for GitHub Actions to test.

## Study plan

| Week | Level | Module | Time | Evidence to keep |
| --- | --- | --- | --- | --- |
| 1 | Beginner | 1. Repositories and Markdown | 45 min | README, learning log, and commit link |
| 1 | Beginner | 2. Local Git and branches | 75 min | Pushed branch and commit hash |
| 2 | Intermediate | 3. Issues, pull requests, and reviews | 75 min | Closed issue and merged pull request |
| 2 | Intermediate | 4. Merge conflicts and recovery | 90 min | Merge commit, revert commit, and explanation |
| 3 | Advanced | 5. Projects, milestones, and releases | 60 min | Project board, closed milestone, and release |
| 3 | Advanced | 6. Continuous integration with Actions | 90 min | Failed and successful runs for the same PR |
| 4 | Expert | 7. Repository governance | 75 min | Active rule and evidence that it blocks a failing PR |
| 4 | Expert | 8. Release and rollback drill | 120 min | Incident, corrective PR, release, and regression test |

Allow about **10½ hours** across four weeks. For each module, read the lesson, follow the worked example, and then do the exercise. In `learning-log.md`, record the evidence link or commit hash, one thing you learned, and one question to revisit. Check off the module when you can demonstrate its completion check.

**Setup.** You need a GitHub account and a browser. Install Git before Module 2 and Python 3 before Module 6. Git Bash works for the examples on Windows. The commands assume the default branch is called `main`. Replace `YOUR-USERNAME` and sample issue numbers with your own values. Solo practice works throughout. Module 7 explains when a second person is needed to practice enforced review.

## Beginner

### 1. Repositories and Markdown · 45 minutes

**Goal.** Explain how a repository, branch, and commit relate, and make your first change in the browser.

**Lesson.** Git tracks changes to files. GitHub hosts Git repositories and adds tools for collaboration. A repository holds the files and their history. A commit records a snapshot and a message describing the change. A branch is a named pointer that advances as commits are added. The default branch is the repository’s usual starting point. GitHub displays the README on the repository’s main page, so it’s a good place to explain what the repository contains.

**Worked example.** On GitHub, create `github-training-lab` with a README. Private is a reasonable starting choice. If you have a personal GitHub Free account and want to practice live repository rules in Module 7, a public repository with fictional material is an option. On the repository’s **Code** tab, open `README.md`, use the pencil icon to edit it, and add this text:

```markdown
# GitHub training lab

A practice repository for learning Git and GitHub.

## Progress

- [ ] Create my first repository
- [ ] Make my first local commit

Read the [learning log](learning-log.md).
```

Preview the Markdown, then commit with the message `Describe the training lab`. The relative link points to a file in the same directory. It will work once you create that file.

**Exercise.** In the browser, create `learning-log.md` on the default branch with a heading and a line that says `Practice status: ready`. Leave that line in place for Module 4. Mark the first README task complete and write a commit message that describes what you changed.

**Completion check.** The README link opens the log, the task displays as checked, and you can open the commit that added the log and explain what its diff shows.

### 2. Local Git and branches · 75 minutes

**Goal.** Clone a repository, create a local commit on a branch, and publish it.

**Lesson.** Your working tree contains the files you edit. The staging area holds the changes selected for the next commit. A commit goes into local history when you run `git commit`. A push publishes commits to a remote such as `origin`, the default name Git gives the repository you cloned from. A fetch updates your view of remote branches. A pull fetches and integrates changes into your current branch.

**Worked example.** Replace the username and run these commands. If Git asks for your commit identity, set it for this repository with `git config user.name "Your Name"` and `git config user.email "your-commit-email"`. You can use the GitHub-provided no-reply address shown in your GitHub email settings.

```bash
git clone https://github.com/YOUR-USERNAME/github-training-lab.git
cd github-training-lab
git remote -v
git switch -c add-git-notes
git status
```

Open `learning-log.md` in your editor and add a sentence describing `git status`. Then inspect, stage, commit, and push. If prompted to authenticate, follow your Git credential manager’s sign-in flow.

```bash
git diff
git add learning-log.md
git diff --staged
git commit -m "Document git status"
git log -1 --oneline
git push -u origin add-git-notes
```

`git diff` shows unstaged tracked changes. `git diff --staged` shows what the next commit will include. `-u` sets the remote branch as the upstream, so later pushes on this branch can use `git push`.

**Exercise.** Add explanations of two more commands to the log, make a second commit, and push. Switch to `main` and run `git pull --ff-only`. Compare the log on `main` and `add-git-notes` using `git log -1 --oneline` on each branch. Leave the feature branch open for Module 3.

**Completion check.** GitHub shows both commits on `add-git-notes`, the new entries appear only on that branch, and `git status` reports a clean working tree.

## Intermediate

### 3. Issues, pull requests, and reviews · 75 minutes

**Goal.** Take a task from an issue through review and merge.

**Lesson.** An issue describes an outcome or problem. A pull request (PR) proposes changes to a base branch, shows the diff, and gives reviewers a place to discuss it. Review against the acceptance criteria. Look for missing steps, unrelated changes, and wording a new reader could misunderstand. For a PR targeting the default branch, a line such as `Closes #1` in its description links issue 1 and closes it when the PR merges.

**Worked example.** Create an issue titled **Document three everyday Git commands**. Give it two criteria: the log contains three commands, and each command has a one-sentence explanation. Open a PR from `add-git-notes` into `main`. Use the real issue number in the closing line:

```markdown
## Change

Add three everyday Git commands to the learning log.

## Verification

Read each entry and check that it names the command and explains when to use it.

Closes #1
```

Open **Files changed** and compare the diff to the criteria. Merge when both criteria are met. Then update your local default branch with `git switch main` followed by `git pull --ff-only`.

**Exercise.** Create a second issue to add a **How to use this repository** section to the README. Give it two criteria: include the order a new learner should follow, and include a working relative link to the log. Create a fresh branch from updated `main`, make the change, and open a PR. Ask someone to review it or record a self-review as a PR comment. Make one follow-up commit based on a specific review observation, then merge.

**Completion check.** The issue closes on merge, the PR shows the follow-up commit, and the final README satisfies both criteria.

### 4. Merge conflicts and recovery · 90 minutes

**Goal.** Resolve an overlapping edit and undo a commit without rewriting history.

**Lesson.** Git can combine many independent changes automatically. When two branches edit the same line differently, Git may stop and ask you to choose the final text. Conflict markers identify the two versions. Once you finish the edit and stage the resolved file, you can complete the merge. A revert creates a new commit that reverses an earlier commit’s changes. It leaves both commits visible in history.

**Worked example.** Update local `main`. Create two branches from that same point:

```bash
git switch main
git pull --ff-only
git branch conflict-a
git switch -c conflict-b
```

On `conflict-b`, change `Practice status: ready` in `learning-log.md` to `Practice status: in progress` and commit it. Switch with `git switch conflict-a`, change the same original line to `Practice status: fundamentals complete`, and commit it. Run `git merge conflict-b` while on `conflict-a`. You should see a conflict. Run `git status`, then open the file. The section between `<<<<<<<` and `=======` is the current branch’s version, and the section below `=======` is the incoming version. Delete the markers and keep a single combined line: `Practice status: fundamentals complete, collaboration in progress`.

```bash
git add learning-log.md
git diff --staged
git commit -m "Resolve practice status conflict"
git log --oneline --graph --all -12
```

If you want to restart while the merge is in progress, `git merge --abort` takes you back to the pre-merge state. Start a merge with a clean working tree so it is easier to recover.

**Exercise.** On `conflict-a`, make a one-file commit that replaces the status with `Practice status: obsolete`. Inspect the commit with `git show HEAD`, then undo it with `git revert --no-edit HEAD`. Push `conflict-a` and open a PR to `main`. Use **Create a merge commit** if available to preserve the individual practice commits on `main`. If your repository only allows squashing or rebasing, retain the two evidence commit links before merging.

**Completion check.** The final line contains the combined wording. You can point to the merge and revert commits and explain why the revert remains visible in history.

## Advanced

### 5. Projects, milestones, and releases · 60 minutes

**Goal.** Plan two changes, track them to completion, and publish a release.

**Lesson.** Labels describe work, such as `documentation` or `bug`. A milestone groups repository issues and PRs toward one outcome. A GitHub Project gives you a board or table for work in progress. A Git tag identifies a specific revision. A GitHub release associates a tag with a title, release notes, and optional assets.

**Worked example.** Create a repository milestone named `v1.0.0`. Create an issue titled **Add a glossary to the lab** with a criterion to define five terms you’ve used. Apply the `documentation` label and assign the milestone. In your GitHub Projects area, create a project named **GitHub Training**, choose a board view, and add the issue by pasting its URL. Move it from **Todo** to **In Progress** when you start. After the linked PR merges, check that the issue closed and set the card to **Done** if the board hasn’t updated automatically.

**Exercise.** Complete the glossary issue and a second issue for adding a progress summary to the README. Track both in the same milestone and project. From the repository’s **Releases** area, draft a release. Create the tag `v1.0.0` from the default branch after both merges. Give the release a title and two notes describing what changed, with PR links. Publish the release and close the milestone.

**Completion check.** Both project cards are Done, the milestone is closed, and opening the repository at the release tag shows both changes.

### 6. Continuous integration with Actions · 90 minutes

**Goal.** Set up an automated check and diagnose a failed run.

**Lesson.** A workflow is a YAML file under `.github/workflows/`. An event starts it, a runner executes each job, and steps run shell commands or reuse actions. Continuous integration (CI) runs the same check for each proposed change, so you can review code and test results together.

**Worked example.** From updated `main`, create a branch called `add-ci` and add the following three files. The program trims spaces around a name and uses `friend` when the trimmed name is empty.

`greeting.py`

```python
def greeting(name: str) -> str:
    return f"Hello, {name.strip() or 'friend'}!"
```

`test_greeting.py`

```python
import unittest

from greeting import greeting


class GreetingTests(unittest.TestCase):
    def test_given_name(self):
        self.assertEqual(greeting("Ada"), "Hello, Ada!")

    def test_empty_name(self):
        self.assertEqual(greeting(""), "Hello, friend!")
```

`.github/workflows/tests.yml`

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Run unit tests
        run: python -m unittest -v
```

Run `python -m unittest -v` from the repository root. Use `py -3` on Windows or `python3` if that is how your shell launches Python. Two tests should pass. Commit only the three named files, since Python can generate local cache files. Push the branch, open a PR, and find the `unit-tests` job. If prompted, enable Actions for the practice repository.

**Exercise.** On the same branch, change `'friend'` to `'guest'` in the program, commit, and push. Open the failed job and find the test name, expected value, and actual value. Restore `'friend'`, run the tests locally, and push the fix. Merge after the latest run passes.

**Completion check.** The same PR has a failed run and a passing run for different commits. You can explain why `test_empty_name` failed and show that the workflow also ran after the merge to `main`.

## Expert

### 7. Repository governance · 75 minutes

**Goal.** Set a merge policy and prove that the required check enforces it.

**Lesson.** A branch ruleset can require changes to arrive through PRs and require CI to pass before merging. Required checks evaluate the proposed revision. CODEOWNERS identifies who should review changes to specific paths. The review requirement and the CI requirement cover different decisions. Workflow permissions control what the workflow token can do. The lab’s workflow reads repository contents and runs tests.

**Worked example.** Go to **Settings → Rules → Rulesets**, create a branch ruleset, and target the default branch. Set enforcement to **Active**, require a pull request before merging, and require the status check produced by `unit-tests`. Select the check name GitHub displays after it has run. Leave the bypass list empty for this exercise so you can test the same rules a contributor sees. If the check isn’t selectable yet, open a PR and let the job run, then return to the ruleset.

**Solo setup.** Leave the required approval count at zero. If you have a collaborator with write access, you can add `.github/CODEOWNERS` through a PR. Put `/.github/workflows/ @COLLABORATOR-USERNAME` on its own line. Once it’s on the base branch, a later PR that changes the workflow can demonstrate a review request. Require a code-owner approval only if an eligible collaborator is available to review a PR they didn’t author.

**Exercise.** Create a PR that changes the fallback greeting to `guest`. Let the check fail and record the merge box’s blocked state. Restore `friend`, then add a small valid documentation change so the branch still has a diff. Push and record the passing, mergeable state once all configured requirements are satisfied. Merge the documentation change.

**Completion check.** You have evidence of both outcomes and can name the policy responsible for each. If rulesets are unavailable on your private repository, run the exercise in a public sandbox containing only practice material. If you prefer to stay private, write down the intended rule settings and capture the change from failing to passing CI. Mark enforcement as unverified in your log.

### 8. Release and rollback drill · 120 minutes

**Goal.** Diagnose a regression that passed CI, recover through a PR, and verify that the same fault will be caught next time.

**Lesson.** Passing tests confirm only the behavior they check. Module 6 tests a regular name and an empty name. It leaves a gap for a name with surrounding spaces. A rollback restores behavior by reversing a change. A regression test reproduces the failure and protects the corrected behavior going forward.

**Worked example.** Release a working baseline as `v1.0.1` from current `main`. Confirm that `greeting("  Ada  ")` returns `Hello, Ada!`. Next create a branch and replace `name.strip()` with `name` in `greeting.py`. Open a PR and confirm the two existing tests still pass. Merge and record the hash of the commit on `main` that introduced the change. Use a squash merge if available, so the change lands as one ordinary commit. If you use a merge commit, identify the individual code-change commit with `git log --oneline` and confirm its diff with `git show HASH`. Publish the simulated bad lab release as `v1.0.2`.

**Exercise.**

1. Open a practice incident issue. List the affected tag, the input `"  Ada  "`, the expected value `"Hello, Ada!"`, the actual value `"Hello,   Ada  !"`, and the original PR link.
2. Update local `main` and start a corrective branch. Add this method to `GreetingTests` and run the test suite. Record the failure in the issue.

   ```python
       def test_name_with_surrounding_spaces(self):
           self.assertEqual(greeting("  Ada  "), "Hello, Ada!")
   ```

3. Commit the new test locally. Replace `HASH` with the actual code-change commit hash and run `git revert --no-edit HASH`. Run the full suite again and confirm that all three tests pass.
4. Push the corrective branch and open a PR that references the incident and the original change. Include the failing and passing test results. Merge after CI passes, then publish `v1.0.3` from the corrected default branch. Link the original and corrective PRs in the release notes.
5. Write a three-step rollback guide in your log covering how to identify the change, reverse it through a PR, and verify the release. Explain why the original CI run passed and how the added test changes that.

**Completion check.** The incident links the affected and corrected releases, the corrective PR has passing CI, and all three tests pass at `v1.0.3`. You can explain the timeline from the original change to recovery using repository links.

## Official reference material

- GitHub browser basics and closing keywords. [Hello World](https://docs.github.com/en/get-started/start-your-journey/hello-world) · [Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
- Local Git and recovery. [Git reference](https://git-scm.com/docs) · [Resolving a merge conflict](https://git-scm.com/docs/git-merge#_how_to_resolve_conflicts) · [Git revert](https://git-scm.com/docs/git-revert)
- Tracking work and shipping a release. [Projects quickstart](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/quickstart-for-projects) · [Managing releases](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)
- Automation and branch policies. [Building and testing Python](https://docs.github.com/en/actions/tutorials/build-and-test-code/python) · [Creating rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository) · [Ruleset availability and options](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) · [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
