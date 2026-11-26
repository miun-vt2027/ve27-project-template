# DT002G Project – Group X

> Replace this heading with your project title. Keep the "Setup" and "How we work" sections until the course ends.

**Project board:** <!-- paste the link to your GitHub Project -->
**Group members:** <!-- names and GitHub usernames -->

---

## Setup (once per group, about 5 minutes)

One group member does steps 1–6. Do them **in this order**.

1. **Create the repository.** On this template page, click **Use this template → Create a new repository**. Owner: your own account. Visibility: Private.
2. **Add people to the repository.** Repository → **Settings → Collaborators → Add people**: add every group member and the teacher (`TEACHER-USERNAME`).
3. **Copy the project board.** Open the course template board: `TEMPLATE-PROJECT-LINK`. Click **⋯ (top right) → Make a copy**. Owner: your own account. Name: `DT002G – Group X`. Tick **Draft issues will be copied**.
4. **Add people to the board.** In your new board: **⋯ → Settings → Manage access**: add every group member and the teacher with **Write** access.
5. **Connect the board to the repository.**
   - Repository → **Projects** tab → **Link a project** → choose your board.
   - In the board: **⋯ → Workflows → Auto-add to project** → **Edit** → choose your repository, filter `is:issue,pr` → **Save and turn on workflow**.
6. **Run the course setup.** Repository → **Actions** → **Course setup (run once)** → **Run workflow**. This creates the milestones M1–M4 and the labels. (If Actions asks you to enable workflows, click the green button first.)

Then paste the repository and board links into Section 3 of your Project Proposal.

---

## How we work

### From requirement to done

```
Requirement issue  →  Task sub-issues  →  Branch  →  Pull request  →  Review  →  Merge  →  Done
```

1. **Requirements:** create one issue per SRS requirement with the **Requirement** template.
2. **Tasks:** break each requirement into tasks with **Create sub-issue**. A task should fit in one week for one person.
3. **Plan the week:** in the board, set **Assignee**, **Week** (iteration) and **Milestone** for each task you take.
4. **Work:** move the card to **In progress**. Create a branch for the task, e.g. `12-login-form`.
5. **Pull request:** open a PR with `Fixes #12` in the description and tick the Definition of Done boxes. Move the card to **Review**.
6. **Review:** another group member reviews and approves. The **Definition of Done check** must be green.
7. **Merge:** after merging, the issue closes and the card moves to **Done** automatically. Log your **Hours** on the card.

### Weekly meeting (15–30 min)
- Look at the **This week** view: what is done, what is stuck?
- Plan the next week's tasks.
- Write decisions or risks as issues with the label `decision` or `risk`.

### Labels

| Label | Use for |
|---|---|
| `requirement` | A requirement from the SRS (parent issue) |
| `task` | A piece of work, usually a sub-issue of a requirement |
| `bug` | Something that does not work |
| `documentation` | README, report or code documentation |
| `decision` | An important decision and why you made it |
| `risk` | Something that may delay or threaten the project |
| `blocked` | Cannot continue until something else is done |

### Changing your Definition of Done
If your group changes its DoD in the Project Proposal, update the checklists in
`.github/pull_request_template.md` and `.github/ISSUE_TEMPLATE/task.md` so they match.
