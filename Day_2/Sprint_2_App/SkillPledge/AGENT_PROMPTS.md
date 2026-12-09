# AGENT_PROMPTS.md – Sprint 2

Prompts for the **GitHub Copilot app (AI coding agent)** in **Coding Sprint 2** (Tuesday, 8 December, 11:30–15:00). The agent reads your repository itself – **you do not paste any code**. Each prompt is one user story from our backlog (Lecture 1) with its acceptance criteria.

**Sprint 2 goal:** by 13:00 every team can create, list, edit and delete a project (Must: **US2**, **US4**). By 15:00 students can offer their knowledge (Should: **US5**, **US6**).

> **How to use these prompts with the GitHub Copilot app**
> 1. In the app: **+** next to *Sessions* → **Open local folder** → choose your team repository (the folder you cloned in Visual Studio or GitHub Desktop).
> 2. **+ New session**, mode **Interactive**, paste **one** prompt, press Enter. **One session = one user story** – the agent works on its own branch.
> 3. Better still: start the session **from the issue** on your board, then paste the prompt. The agent then knows the issue number for `Fixes #…`.
> 4. The agent shows a plan first and waits for your OK. Read it. Say *"OK, go on"* or tell it what to change.
> 5. When it is done: read the diff, **build and run in Visual Studio**, check every acceptance criterion in the browser, then **Create PR** → a teammate reviews → the team lead clicks **Merge**.
> 6. **After every merge, everyone pulls the default branch** (GitHub Desktop: *Current branch: master* → **Fetch origin / Pull origin**; Visual Studio: *Git → Pull*). Only then start the next prompt that depends on it.
> 7. Keep tasks small – agent work uses your monthly Copilot credits. Shared lab computer: sign out of the app at the end of the day.
>
> These prompts **build** the app. To **understand** code, use `PROMPTS_READY.md` and `PROMPTS.md`.

> ⚠️ **Push is not the same as "in the repository".** The agent always works on its **own branch** (for example `kevin-hummel-…-implement-us1`). Its commits reach the default branch **only when the pull request is merged**. On GitHub → *Branches*: a branch with **Ahead > 0 and no pull request** is work the team cannot see – open a PR for it or delete it on purpose. The team lead checks this page at every sync point.
> 
> **main or master?** These prompts say `main`. If your repository's default branch is called `master` (the Visual Studio template creates `master`), read every `main` as `master` – it is the same thing.

> **Before you start:** your team has `.github/copilot-instructions.md` from Sprint 1 (prompt 0 in Sprint 1's AGENT_PROMPTS.md). If not, run that prompt first.
> **No database changes in this sprint** – the models Project, Skill and Pledge already have everything. So the stories do not need migrations and can be built in parallel.

## Who does what – without merge conflicts

| # | Prompt | Who (suggestion) | Depends on | Files it changes |
|---|---|---|---|---|
| 1 | US2 Post a project | Developer 1 | – | `ViewModels/ProjectFormViewModel.cs`, `ProjectsController` (Create), `Create.cshtml`, `_ProjectForm.cshtml`, `Index.cshtml` (button) |
| 2 | US4a Delete my project | Developer 2 | – | `ProjectsController` (Delete), `Delete.cshtml`, `Details.cshtml` (button) |
| 3 | US4b Edit my project | Developer 1 | #1 merged | `ProjectsController` (Edit), `Edit.cshtml` |
| 4 | Messages after saving | UX & design | – | `_Layout.cshtml` |
| — | **13:00 checkpoint: Create, Read, Update, Delete work on main** | | | |
| 5 | US5 Offer knowledge (pledge) | Developer 2 | #2 merged | `ViewModels/PledgeFormViewModel.cs`, `PledgesController`, `Views/Pledges/Create.cshtml`, `Details.cshtml` |
| 6 | US6 Skills covered progress | Developer 3 / UX | – | `Views/Shared/_SkillsProgress.cshtml`, `Index.cshtml`, `Details.cshtml` |
| 7 | Could: search and filter | Developer 3 | #6 merged | `ProjectsController` (Index), `Index.cshtml` |
| 8 | Could: deadline countdown | UX & design | – | `Views/Shared/_DeadlineInfo.cshtml`, `Index.cshtml`, `Details.cshtml` |
| R | Review a pull request | Reviewer | – | none |
| M | Merge main into my branch | Anyone with a conflict | – | the conflicted files |

Two people changing `ProjectsController.cs` or `Details.cshtml` at the same time is normal – merge small pull requests often (sync points 12:30 and 14:30), then prompt **M** helps with the conflict.

---

## 1. US2 · Post a project

```text
Implement user story US2 in our ASP.NET Core MVC app SkillPledge.

User story: As a student with an idea, I want to post a project with the skills it needs,
so that students from other fields can help.

Acceptance criteria:
- Given I am logged in, when I enter a title, description, a future deadline and at least one
  skill and click Post, then the project appears in the list with status Open and I am the owner.
- Given I am logged in and the form is filled, when I choose no skill and click Post,
  then I see "Choose at least one skill" and nothing is saved.
- Given I am logged in, when I choose a deadline today or in the past, then I see
  "The deadline must be in the future" and nothing is saved.
- Given I am not logged in, when I open Post a project, then I am sent to the login page.

How to build it:
- Create ViewModels/ProjectFormViewModel.cs: Id, Title, Description, Deadline (DateTime?, required),
  Status, SelectedSkillIds (List<int>) and AvailableSkills (List<SelectListItem>, [ValidateNever]).
  Add @using SkillPledge.ViewModels to Views/_ViewImports.cshtml.
- In ProjectsController add Create (GET and POST) with [Authorize]. Inject UserManager<IdentityUser>
  to get the owner id. The owner and the status Open are set in the controller, never by the form.
- Put the form fields in a partial Views/Projects/_ProjectForm.cshtml (title, description, deadline,
  all skills as checkboxes), so that Edit can reuse it later. Views/Projects/Create.cshtml uses it.
- After saving, redirect to the details page of the new project.
- Add a "+ Post a project" button on Views/Projects/Index.cshtml for logged-in users, and
  "Log in to post a project" for others.
Do not change the models or the database. Do not touch Edit, Delete or pledges.
```

---

## 2. US4a · Delete my project

```text
Implement the delete part of user story US4 in our ASP.NET Core MVC app SkillPledge.

User story: As a project owner, I want to delete my project, so that the list stays up to date.

Acceptance criteria:
- Given I own a project with pledges, when I click Delete and confirm, then the project and its
  pledges are gone and I am back on the list.
- Given I own a project, when I click Delete and then Cancel, then the project still exists.
- Given another student owns the project, when I open its delete page by typing the URL
  (/Projects/Delete/<id>), then I see Access denied – also for a POST request.
- Given I am not logged in, when I open the delete page, then I am sent to the login page.

How to build it:
- In ProjectsController add Delete (GET, shows a confirmation page) and DeleteConfirmed
  (POST, [ActionName("Delete")], [ValidateAntiForgeryToken]), both with [Authorize].
- A private helper IsOwner(Project project) compares OwnerId with the logged-in user
  (UserManager<IdentityUser>); return Forbid() for other users.
- Views/Projects/Delete.cshtml: the title, how many pledges will be deleted, a red Delete button
  and a Cancel link back to the details page.
- On Views/Projects/Details.cshtml show a Delete button only to the owner
  (the controller passes the current user id in ViewData["CurrentUserId"]).
The database already deletes pledges together with a project (Cascade) – do not change the model.
Do not touch Create or Edit.
```

---

## 3. US4b · Edit my project

Start this when US2 is merged into main (it reuses `ProjectFormViewModel` and `_ProjectForm`).

```text
Implement the edit part of user story US4 in our ASP.NET Core MVC app SkillPledge.
Pull the latest main (or master) first – Create, ProjectFormViewModel and the partial _ProjectForm already exist.

User story: As a project owner, I want to edit my project, so that it stays up to date.

Acceptance criteria:
- Given I own a project, when I change its description and click Save, then the project page
  shows the new text.
- Given I own a project, when I untick one skill and tick another one and save, then the details
  page shows exactly the new skills.
- Given I own a project, when I change the status to In progress, then the badge shows In progress
  and the project no longer accepts new pledges later.
- Given another student owns the project, when I open its edit page by typing the URL,
  then I see Access denied.

How to build it:
- In ProjectsController add Edit (GET and POST) with [Authorize] and the owner check
  (reuse IsOwner if it exists, otherwise add it).
- Reuse ProjectFormViewModel and _ProjectForm. Show the Status drop-down only on the Edit page
  (for example ViewData["ShowStatus"] = true). In Edit, an old deadline that is already in the past
  may stay; only a changed deadline must be in the future.
- Load the project with Include(p => p.SkillsNeeded) and update the skills: clear the list,
  then add the selected ones.
- Views/Projects/Edit.cshtml and an Edit button on the details page, only for the owner.
Do not change the models or the database. Do not change the Create action except to share helpers.
```

---

## 4. Messages after saving

```text
In our ASP.NET Core MVC app SkillPledge, users see no confirmation after they save something.

Acceptance criteria:
- Given a controller sets TempData["Message"], when the next page opens, then a green Bootstrap
  alert with the text is shown once at the top of the page and can be closed.
- Given a controller sets TempData["Error"], then a red alert is shown the same way.
- Given I reload the page, then the alert is gone.

Change only Views/Shared/_Layout.cshtml (above @RenderBody()). Do not change controllers –
the other developers will set TempData["Message"] in their actions.
Then tell me which one line a developer adds to an action to show a message.
```

---

## 5. US5 · Offer my knowledge (pledge)

```text
Implement user story US5 in our ASP.NET Core MVC app SkillPledge. Pull the latest main (or master) first.

User story: As a student, I want to offer a skill and a number of hours to a project,
so that I back it with my knowledge.

Acceptance criteria:
- Given I am logged in and the project is Open, when I choose one of the skills the project needs,
  enter 5 hours and a message and click Offer, then my pledge appears on the project page.
- Given I own the project, then I see no Offer button, and opening the pledge page by URL
  shows "You cannot pledge to your own project".
- Given the project is In progress or Completed, then nobody can pledge to it.
- Given I enter 0 or 500 hours, then I see "Offer between 1 and 200 hours" and nothing is saved.
- Given I change the skill id in the browser to a skill the project does not need,
  then I see "This project does not need that skill" and nothing is saved.
- Given I am not logged in, then the button says "Log in to offer your knowledge".
- Given I made a pledge, when I click Withdraw next to it and confirm, then it is removed.
  Only my own pledges have a Withdraw button, and Withdraw is a POST with an anti-forgery token.

How to build it:
- ViewModels/PledgeFormViewModel.cs: ProjectId, ProjectTitle, SkillId (int?, required), Hours
  (Range 1–200, default 5), Message (max 500), SkillOptions (only the skills this project needs).
- Controllers/PledgesController.cs with [Authorize]: Create (GET and POST) and Withdraw (POST).
  Put the business rules in one private method that returns an error text or null.
- Views/Pledges/Create.cshtml and, on Views/Projects/Details.cshtml, the Offer button and the
  Withdraw buttons in the pledges table.
Use the Pledge model as it is – no database changes.
```

---

## 6. US6 · Skills covered progress

```text
Implement user story US6 in our ASP.NET Core MVC app SkillPledge.

User story: As a project owner, I want to see how many needed skills are covered,
so that I know what help is missing.

A needed skill is "covered" when at least one pledge of the project offers that skill.

Acceptance criteria:
- Given a project needs 3 skills and pledges cover 1 of them, then I see "1 of 3 skills covered"
  and a progress bar at about 33 % – on the projects list and on the details page.
- Given all needed skills are covered, then the bar is full and green.
- Given a project has no pledges, then I see "0 of 3 skills covered" and an empty bar – no error.
- The skill chips of covered skills are marked (for example a ✓ and another colour).

How to build it:
- A partial view Views/Shared/_SkillsProgress.cshtml with model Project and a Bootstrap 5 progress bar.
- Use it in Views/Projects/Index.cshtml (on each card) and Views/Projects/Details.cshtml.
- Check that the queries in ProjectsController load SkillsNeeded and Pledges (Include) –
  otherwise the numbers are wrong. Add a small CSS class for covered chips in wwwroot/css/site.css.
Do not change the models or the controllers' logic.
```

---

## 7. Could have · Search and filter by skill

```text
Add search and a skill filter to the projects list of our ASP.NET Core MVC app SkillPledge.
Pull the latest main (or master) first.

Acceptance criteria:
- Given I type "game" in the search box and click Filter, then I see only projects with "game"
  in the title or description.
- Given I choose the skill Marketing, then I see only projects that need Marketing.
- Given I use both, then both conditions apply.
- The filter is in the URL (GET form), stays filled in after filtering, and Clear shows all projects.
- Given nothing matches, then I see "No projects found" – not an error.

Change only the Index action of ProjectsController (parameters search and skillId,
build the query step by step with IQueryable) and Views/Projects/Index.cshtml.
Keep everything else on the cards (skills, progress bar, buttons) as it is.
```

---

## 8. Could have · Deadline countdown

```text
Add a deadline countdown to our ASP.NET Core MVC app SkillPledge.

Acceptance criteria:
- Given the deadline is in 12 days, then the project shows "12 days left".
- Given the deadline is today, then it shows "Last day!" in orange; tomorrow → "1 day left".
- Given the deadline is in 7 days or less, then the text is orange; when it has passed,
  it shows "Deadline passed" in grey.
- It is shown on every card on the projects list and on the details page.

Build a partial view Views/Shared/_DeadlineInfo.cshtml (model: DateTime) and use it in
Views/Projects/Index.cshtml and Views/Projects/Details.cshtml. Use DateTime.Today for the
calculation. Do not change controllers or models.
```

---

## R. Review a pull request

Start a session **on the branch of the pull request** (or from the pull request in the app).

```text
Review the changes on this branch compared with the default branch (main or master), like a senior developer, before we merge.
Do not change any code in this session.

1. Which user story does this branch implement? Check every acceptance criterion of that story
   (from the issue or the pull request text) and tell me for each: met / not met / cannot tell – and why.
2. Check: owner checks (Forbid) on every Edit/Delete/Withdraw action, [Authorize] and
   [ValidateAntiForgeryToken] on POST actions, view models instead of entities in forms,
   validation messages, Include() calls, and files changed that the story does not need.
3. Check that nothing only works on one computer (paths, connection strings, passwords).
4. List the problems by importance (must fix / should fix / nice to have) with file and line.
5. Tell me how to test the branch in 5 steps in the browser.
```

---

## M. Merge main into my branch

```text
Merge the latest default branch into this branch so that our pull request can be merged.
Our default branch is main or master – check which one exists on origin and use it.

1. Fetch and merge origin/main (or origin/master) into this branch.
2. If there are conflicts, do NOT resolve them on your own. For each conflicted file show me
   both versions side by side in plain words: what my branch wants and what main wants.
   Then propose a version that keeps both features and wait for my OK.
3. If ApplicationDbContextModelSnapshot.cs or a migration is in conflict, stop and explain –
   we decide that with the whole team.
4. After the merge run dotnet build and fix only errors caused by the merge.
5. Tell me what to test in the browser to see that both features still work.
```

---

*AI is your pair programmer, not your replacement: if you cannot explain a changed line in the review, it does not go into main.*
