# DT002G Project – Group X

> Replace this heading with your project title. Keep the "Getting started" and "How we work" sections until the course ends.

**Group members:** <!-- names and GitHub usernames -->

---

## Getting started

Your teacher has already created this repository and your group's project board, connected them, and set up the milestones (M1–M4) and labels. You only need to do the steps below.

### Every group member
1. **Accept the invitation.** Check your email, or go to [github.com/miun-vt2027](https://github.com/miun-vt2027) and accept the invitation to the organization.
2. **Find your board.** In this repository, open the **Projects** tab. Your group's board is listed there. Bookmark it.
3. **Clone the repository** to your computer.
4. **Link your commits to your account.** Set your Git email to the email you use on GitHub. Otherwise your commits will not count as yours:
   ```bash
   git config --global user.email "you@example.com"
   ```

### Check together (2 minutes)
- Under **Issues → Milestones** you can see M1–M4.
- The board shows the week 5 tasks in the **Todo** column.

If something is missing or you cannot open the repository or the board, contact your teacher.

---

## How we work

### From requirement to done

```
Requirement issue  →  Task sub-issues  →  Branch  →  Pull request  →  Review  →  Merge  →  Done
```

1. **Requirements:** create one issue per SRS requirement with the **Requirement** template.
2. **Tasks:** break each requirement into tasks with **Create sub-issue**. A task should fit in one week for one person.
3. **Plan the week:** on the board, set **Assignee** and **Week** for each task you take. Set the **Milestone** on the issue.
4. **Work:** move the card to **In progress**. Create a branch for the task, e.g. `12-login-form`.
5. **Pull request:** open a PR with `Fixes #12` in the description and tick the Definition of Done boxes. Move the card to **Review**.
6. **Review:** another group member reviews and approves. The **Definition of Done check** must be green.
7. **Merge:** after merging, the issue closes and the card moves to **Done** automatically. Log your **Hours** on the card.

New issues and pull requests are added to the board automatically.

### Weekly meeting (15–30 min)
- On the board, type `week:@current` in the filter bar to see this week's tasks: what is done, what is stuck?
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
