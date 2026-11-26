# Teacher setup – DT002G GitHub template

You prepare two things once: a **template repository** and a **template project board**.
Students then copy both (see the student README in the repository).

---

## 1. Template repository

1. Create a new **public** repository in your account, e.g. `dt002g-project-template`.
2. Upload the contents of the `dt002g-project-template` folder. Keep the hidden `.github` folder.
3. Repository → **Settings → General** → tick **Template repository**.
4. Edit `README.md`: replace `TEACHER-USERNAME` with your GitHub username, and `TEMPLATE-PROJECT-LINK` with the link to the board from step 2.
5. Check the milestone dates at the top of `.github/workflows/setup.yml` (`M1_DUE` … `M4_DUE`). An empty value means no due date.

---

## 2. Template project board

Create it in your **personal account**: your profile → **Projects → New project → Board**. Name it `DT002G Project Template`.

### Fields (board → ⋯ → Settings → Custom fields)

| Field | Type | Settings |
|---|---|---|
| Status | (built in) | Options: `Todo`, `In progress`, `Review`, `Done` |
| Week | Iteration | Length 1 week, starting Monday of week 5; 8 iterations |
| Hours | Number | |
| Priority | Single select | `High`, `Medium`, `Low` |

### Views

| View | Layout | Settings |
|---|---|---|
| Board | Board | Columns by Status |
| This week | Board | Filter `iteration:@current` |
| Backlog | Table | Show Assignees, Status, Week, Milestone, Hours, Parent issue; group by Milestone |
| Plan | Roadmap | Dates from the Week field |

### Workflows (⋯ → Workflows)
Turn on:
- **Item added to project** → Status `Todo`
- **Item reopened** → Status `In progress`
- **Item closed** → Status `Done` (on by default)
- **Pull request merged** → Status `Done` (on by default)

Do **not** set up Auto-add here: it is not copied, and students set it up in step 5 of their README.

### Charts (Insights icon, top right)
Private projects on the free plan can save two charts, so the template has exactly two:
1. **Hours per member:** bar chart, X-axis `Assignees`, Y-axis `Sum of Hours`.
2. **Done per week:** bar chart, filter `status:Done`, X-axis `Week`.

### Draft issues (starter tasks for week 5)
Add these as draft issues in the Board view:
- Set up the repository and development environment
- Write the Project Proposal (including DoD and Teamwork Contract)
- Agree on the weekly meeting time
- Each member: add yourself to the board and log your first hours

### Make it public
Board → ⋯ → **Settings → Visibility → Public**. Students need this to copy it.

---

## 3. Test before the course starts
Use a second GitHub account (or ask a colleague) to run the whole student README once. Check that:
- **Make a copy** works from that account and the fields, views, charts and draft issues are copied;
- **Course setup** creates the four milestones and the labels;
- a test PR without `Fixes #…` gets a red **Definition of Done check**, and turns green once it is fixed.

## Notes
- On private repositories with the free plan, branch protection may not be available, so the DoD check **cannot block** a merge. It shows a red ✗; the rule "do not merge with a red check" is part of the DoD.
- Students on the free plan can have one auto-add workflow per project, which is all this setup uses.
