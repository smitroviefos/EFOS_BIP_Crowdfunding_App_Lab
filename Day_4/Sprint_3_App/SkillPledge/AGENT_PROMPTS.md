# AGENT_PROMPTS.md – Sprint 3

Prompts for the **GitHub Copilot app (AI coding agent)** in **Coding Sprint 3** (Thursday, 10 December, 09:30–13:00). The agent reads your repository itself – **you do not paste any code**. The first prompts are the last user stories from our backlog (Lecture 1); after the **feature freeze at 11:30** only testing, fixing and polishing.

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
> **Must and Should first.** If US2, US4, US5 or US6 do not work on main yet, finish them with the prompts from Sprint 2 – no new features before that.

| # | Prompt | When | Who (suggestion) | Files it changes |
|---|---|---|---|---|
| 1 | US7 Search by skill + sorting | 09:30–11:30 | Developer 1 | `ProjectsController` (Index), `Index.cshtml` |
| 2 | US8 My SkillPledge page | 09:30–11:30 | Developer 2 | `DashboardController`, `ViewModels/DashboardViewModel.cs`, `Views/Dashboard/Index.cshtml`, `_Layout.cshtml` (link) |
| 3 | Business rules for pledges | 09:30–11:30 | Developer 3 | `Models/ProjectRules.cs`, `PledgesController`, `Details.cshtml` |
| 4 | Home page with live numbers | 09:30–11:30 | UX & design | `HomeController`, `ViewModels/HomeViewModel.cs`, `Views/Home/Index.cshtml` |
| — | **11:30 feature freeze – no new features from now on** | | | |
| 5 | Test plan from acceptance criteria | 11:30 | Product owner | `TESTING.md` |
| 6 | Fix a bug from an issue | 11:50–12:40 | Developers | only what the bug needs |
| 7 | Friendly error pages | 11:50–12:40 | Developer | `Program.cs`, `HomeController`, `Views/Shared/StatusCode.cshtml` |
| 8 | Realistic demo data | 11:50–12:40 | Business & pitch | `Data/DbSeeder.cs` |
| 9 | Final README | 11:50–12:40 | Business & pitch | `README.md` |
| 10 | Release check v1.0 | 12:40 | Product owner + one developer | none (report only) |

---

## 1. US7 · Search by skill (and sort the list)

```text
Implement user story US7 in our ASP.NET Core MVC app SkillPledge.

User story: As a student, I want to search projects by skill, so that I quickly find where I can help.

Acceptance criteria:
- Given I choose the skill Marketing, then I see only projects that need Marketing.
- Given I type a word in the search box, then I see only projects with that word in the title
  or description; both filters can be combined.
- Given I choose "Deadline soon", then open projects with the nearest deadline come first;
  "Most pledges" sorts by the number of pledges; the default is "Newest".
- Given I filter and sort, then the URL contains the choices, the form stays filled in,
  and Clear resets everything.
- Given nothing matches, then I see "No projects found" – not an error.

Search or a skill filter may already exist from Sprint 2 – first compare the code in the Index
action of ProjectsController and Views/Projects/Index.cshtml with every criterion and tell me
what is missing. Then add only that (a sort parameter with the values newest, deadline, popular).
Keep the cards as they are. Do not change the database model.
```

---

## 2. US8 · My SkillPledge page

```text
Implement user story US8 in our ASP.NET Core MVC app SkillPledge.

User story: As a student, I want a page with my projects and pledges, so that I see my
involvement at a glance.

Acceptance criteria:
- Given I am logged in, when I click "My SkillPledge" in the menu, then I see two sections:
  "My projects" (title, status, skills covered, number of pledges, links to Edit and Details)
  and "My pledges" (project, skill, hours, and a Withdraw button).
- At the top I see three numbers: my projects, my pledges and the total hours I have offered.
- Given I have no projects or no pledges, then I see a friendly text with a link
  ("Post your first project" / "Browse projects") – not an empty table.
- Given I am not logged in, when I open /Dashboard, then I am sent to the login page.
- Given I withdraw a pledge on this page, then I come back to this page, not to the project.

How to build it:
- Controllers/DashboardController.cs with [Authorize] and an Index action.
- ViewModels/DashboardViewModel.cs with the two lists and the three numbers.
- Views/Dashboard/Index.cshtml with Bootstrap cards and tables; reuse the partials that exist
  (_StatusBadge, _SkillsProgress).
- A menu link "My SkillPledge" in Views/Shared/_Layout.cshtml, only for logged-in users.
- For "come back to this page": let the Withdraw action in PledgesController accept an optional
  returnUrl and redirect there only if Url.IsLocalUrl(returnUrl) is true (no open redirects).
Do not change the database model.
```

---

## 3. Business rules for pledges

```text
Make the pledge rules of our ASP.NET Core MVC app SkillPledge complete and easy to read.

Acceptance criteria:
- Given I already pledged a skill to a project, when I try to pledge the same skill to the same
  project again, then I see "You already offer this skill to this project" and nothing is saved.
- Given the deadline of a project has passed, then nobody can pledge to it, and the details page
  says "The deadline has passed" instead of the Offer button.
- Given I own the project or it is not Open, the existing rules still work.
- When I edit a project, an old deadline in the past may stay, but a changed deadline must be
  in the future.

How to build it:
- Create Models/ProjectRules.cs with small extension methods for Project, for example
  IsDeadlinePassed(), DaysLeft(), AcceptsPledges(), IsSkillCovered(skillId), SkillsCoveredCount(),
  SkillsCoveredPercent() and TotalHours(), each with a one-line comment.
- Use them in PledgesController and in the views (Details, _SkillsProgress, deadline display)
  instead of repeating the same logic. Change the logic only where the criteria above need it.
Do not change the database model. Show me in the summary every place where the old logic was replaced.
```

---

## 4. Home page with live numbers

```text
Make the home page of our ASP.NET Core MVC app SkillPledge ready for Friday's demo.

Acceptance criteria:
- Given I open the home page, then I see the idea in one sentence ("Back projects with your
  knowledge – not with money") and three steps: post a project → students offer skills and
  hours → work together.
- I see four live numbers from the database: open projects, pledges, hours of knowledge pledged
  and skills covered in total.
- I see the 3 newest open projects as small cards with a link to their details page.
- Buttons: "Browse projects" for everyone, "Post a project" for logged-in users,
  "Register" for visitors.
- Given the database has no projects, then the numbers show 0 and there is no error.

Use ViewModels/HomeViewModel.cs, inject ApplicationDbContext into HomeController, and change
Views/Home/Index.cshtml with Bootstrap 5. Reuse existing partials. Add only small styles to
wwwroot/css/site.css. Do not change other pages.
```

---

## 5. Test plan from the acceptance criteria (after the freeze)

```text
Feature freeze: do not change any code in this session.

Read the code of our ASP.NET Core MVC app SkillPledge (controllers, view models, views) and the
user stories US1–US8 of our backlog:
US1 Register and log in · US2 Post a project · US3 Browse open projects ·
US4 Edit or delete my project · US5 Offer knowledge (pledge) · US6 Skills covered progress ·
US7 Search by skill · US8 My projects and pledges.

Create TESTING.md in the root of the repository with:
1. A short "How to test" part: run the app in Development, the two demo accounts from
   Data/DbSeeder.cs, and how to reset the demo data (drop the database, run again).
2. For each user story that exists in the code: a table with the columns ID (T01, T02 …),
   Steps, Expected result, Result (empty), Issue (empty). Include the happy path and at least
   two unhappy paths per story: empty fields, wrong dates, too many hours, a cancelled action,
   another user's project opened by URL, a wrong id, not logged in.
3. A list of stories or criteria you could NOT find in the code – these are gaps, not tests.
Only TESTING.md may change.
```

---

## 6. Fix a bug from an issue

Start this session **from the bug issue** on your board (the swap-test team wrote it), so that the agent sees the steps, expected and actual result.

```text
Fix the bug described in this issue in our ASP.NET Core MVC app SkillPledge.
We are after the feature freeze: fix only this bug, nothing else.

1. Read the issue. Find the code that causes the bug and explain the cause to me in plain words
   BEFORE you change anything. If you cannot find it, tell me which steps to repeat and what to
   look at in Visual Studio (breakpoint, Output window) – do not guess.
2. Propose the smallest fix and wait for my OK.
3. Make the fix. Do not refactor, rename or restyle other code.
4. Run dotnet build.
5. Tell me how to check in the browser that the bug is gone (the steps from the issue) and
   which 2–3 other things to retest so that we know the fix did not break anything.
6. Suggest the commit message in the form "<what was fixed>. Fixes #<issue number>".
   If TESTING.md exists, update the Result column of the related test.
```

---

## 7. Friendly error pages

```text
In our ASP.NET Core MVC app SkillPledge, a wrong URL or an "Access denied" shows a blank
browser error page. Polish this for the demo.

Acceptance criteria:
- Given I open /Projects/Details/9999 or /something-wrong, then I see a page in our layout:
  "Page not found" with a button back to the projects list.
- Given I open another student's edit page, then I see "Access denied – this is not your project"
  in our layout.
- Any other status code shows a short general message in our layout.
- In Development, real exceptions still show the developer exception page.

How to build it: in Program.cs add app.UseStatusCodePagesWithReExecute("/Home/StatusCode/{0}");
add an action StatusCodePage(int code) with [Route("Home/StatusCode/{code:int}")] in HomeController,
and a view Views/Shared/StatusCode.cshtml with Bootstrap. Check that Forbid() from Identity
(redirect to /Identity/Account/AccessDenied) still looks good, and tell me what the user sees.
Do not change other controllers.
```

---

## 8. Realistic demo data

```text
Improve the demo data in Data/DbSeeder.cs of our ASP.NET Core MVC app SkillPledge for Friday's
presentation. Keep the structure of the seeder (it runs only when the database has no projects).

1. 4 demo users with realistic, clearly fake e-mails (…@skillpledge.test) and the same demo
   password as now.
2. 8 realistic projects from different study fields with English texts, for example: a 2D game,
   a zero-waste campus café, a music festival, a tourism startup in Slavonia, a language-exchange
   app for Erasmus students, an online market for local farmers, a podcast about student life,
   a sustainable fashion brand. Different deadlines (5 to 60 days), one In progress, one Completed.
   Each project needs 2–4 of the existing skills.
3. 10 pledges that follow our rules: never to your own project, only skills the project needs,
   1–40 hours, a short friendly message. At least one project has all skills covered and one has none.
No real people's names. Do not change the models.
At the end tell me how to reset the database so that the new data appears
(for Visual Studio and for the dotnet CLI).
```

---

## 9. Final README

```text
Update README.md in the root of our repository for the final presentation of SkillPledge.
Keep our team table and anything we wrote ourselves – do not invent team members.

Sections, short and clear, in English:
1. Idea – two sentences, and the product goal.
2. Features – what works now, grouped by user story US1–US8 (read the code to check what really
   exists; mark anything that is only a prototype or a wireframe).
3. Screens – a list of the main pages with their URLs.
4. Tech stack.
5. How to run – Windows (LocalDB, F5) and Mac (Docker + user secrets, password as [PASSWORD]),
   and the demo accounts from Data/DbSeeder.cs.
6. Testing – a link to TESTING.md if it exists.
7. Where we used AI – keep our list; add a sentence that every change was reviewed by a team member.
8. What we would build next – 3 ideas from our Won't have list.
Only README.md may change.
```

---

## 10. Release check v1.0

```text
We want to release version 1.0 of SkillPledge from main. Do not change any code in this session –
give me a report only.

Check and report:
1. dotnet build in Release: errors and warnings.
2. Leftovers: TODO comments, debug output, unused template pages or links (for example the Privacy
   page text), "test123"-style data, commented-out code blocks.
3. Secrets: any password, connection string with a password or API key in the repository
   (appsettings*.json, code, README). The demo password in DbSeeder is allowed.
4. Every page links back to the projects list; the menu has the same links on every page.
5. The user stories US1–US8: which are done, which are partly done, which are missing.
6. A checklist for us: final merge, fresh clone test on a second computer, git tag v1.0 and push,
   GitHub release, demo computer logged in with demo data.
Order the problems by importance (fix before the release / can be a known issue).
```

---

*AI is your pair programmer, not your replacement: if you cannot explain a changed line in the review, it does not go into main.*
