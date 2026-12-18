<p align="center"><a href="CONTRIBUTING.md">简体中文</a> · <strong>English</strong></p>

# Open World Plan · Build and submit a 3D scene

Send the prompt below to an agent with GitHub access. It asks the agent to **publish your work under your GitHub account**. For a private project, add “Keep this local.”

```text
Create an interactive 3D work for me and use my GitHub account to submit it
publicly to https://github.com/aliensco/open-world-plan.
Upload the files, open a pull request (PR) and send me the PR link.
If I ask to keep it local, skip all public actions.

1. Build the scene
Use my description and attachments. If I haven't named a subject, ask what
I want to recreate. Otherwise, start building. Capture distinctive shapes,
positions, lighting and period details. Make estimates adjustable and label
them clearly. Never infer a private address.
Unless I specify a different tool, create a browser-based index.html with
real 3D geometry, rotation, zoom and a camera reset. Test loading, framing
and controls. Fix problems and capture a preview if possible.

2. Prepare the contribution
Check the signed-in account using an authorized GitHub connector or gh and Git.
Start from the latest main of aliensco/open-world-plan in a clean workspace.
Replace <user> with my GitHub login and <slug> with a short English project name.
Create a unique contribution/<user>/<slug> branch. Preserve existing work.
Put the entry point, source, assets, available preview and a project README.md
in works/<user>/<slug>/. Document authorship, how to run it, tests, estimates,
asset credits and known licenses.
Add the title, author and a relative link to the project folder under
“社区作品” in README.md and “Community creations” in README.en.md.

3. Publish the files
Review the diff, file list and binary assets. Commit only the project folder
and the two new README entries. Exclude secrets, private addresses, location
metadata, original reference photos, chats, unrelated files and material
without redistribution rights. Replace unclear assets with original work.
If I have write access, push the new branch to aliensco/open-world-plan.
Otherwise, create or reuse my fork, push the branch there and open a PR
from my fork to the original repository.
Always target aliensco/open-world-plan on main. Never push directly to main,
force-push or merge the PR yourself.

4. Verify the submission
Use the repository PR template. Include title, creator, directory, preview,
run instructions and test results. Omit the issue if none applies.
Check only completed items. Reuse an existing PR for this submission by
updating its branch. Otherwise open a new PR.
Read the PR back from GitHub. Verify the base repository, branch and changed
files. Return the real PR URL, commit SHA, launch instructions and review status.
A fork alone isn't a submission. Opening a PR doesn't mean it has merged.

If authentication is missing, ask me to connect through GitHub's official
sign-in flow. Never ask for a token. If you cannot upload, deliver the files
and explain the blocker and next step. Report only actions you verified.
```
