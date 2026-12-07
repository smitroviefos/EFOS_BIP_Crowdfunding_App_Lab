# AGENT_PROMPTS.md – Sprint 1

Prompts for the **GitHub Copilot app (AI coding agent)** in **Coding Sprint 1** (Tuesday, 8 December, 10:00–11:30). The agent reads your repository itself – **you do not paste any code**. Each prompt is one user story from our backlog (Lecture 1) with its acceptance criteria.

**Sprint 1 goal:** the app runs on every team computer, talks to the database and shows its first pages. Stories: **US1 Register and log in** and **US3 Browse open projects**.

> **How to use these prompts with the GitHub Copilot app**
> 1. In the app: **+** next to *Sessions* → **Open local folder** → choose your team repository (the folder you cloned in Visual Studio or GitHub Desktop).
> 2. **+ New session**, mode **Interactive**, paste **one** prompt, press Enter. **One session = one user story** – the agent works on its own branch.
> 3. Better still: start the session **from the issue** on your board, then paste the prompt. The agent then knows the issue number for `Fixes #…`.
> 4. The agent shows a plan first and waits for your OK. Read it. Say *"OK, go on"* or tell it what to change.
> 5. When it is done: read the diff, **build and run in Visual Studio**, check every acceptance criterion in the browser, then **Create PR** → a teammate reviews → merge.
> 6. Keep tasks small – agent work uses your monthly Copilot credits. Shared lab computer: sign out of the app at the end of the day.
>
> These prompts **build** the app. To **understand** code, use `PROMPTS_READY.md` and `PROMPTS.md`.

| # | Prompt | Who (suggestion) | Files it changes |
|---|---|---|---|
| 0 | Team rules for the agent | Product owner – **first, before all others** | `.github/copilot-instructions.md` |
| 1 | Check the setup | Developer 1 | `README.md` (run section) |
| 2 | US1 Register and log in | Developer 2 | `_LoginPartial.cshtml`, `Program.cs` (only if needed) |
| 3 | US3 Browse open projects | Developer 3 | `Views/Projects/*`, `ProjectsController.cs` |
| 4 | Team README | Business & pitch | `README.md` (idea and team) |
| B | Plan B: start from an empty project | Only if you have no starter project | many |

---

## 0. Team rules for the agent (do this first)

Copilot reads `.github/copilot-instructions.md` in every session. Write the rules once – then every prompt is shorter and every agent follows the same style.

```text
Create the file .github/copilot-instructions.md in the root of this repository with rules
for every Copilot session in our team. Use exactly this content:

# SkillPledge – rules for Copilot

## The app
SkillPledge is a crowdfunding app where students back projects with knowledge and time
instead of money. A pledge = one skill + a number of hours offered to a project.
Built in an Erasmus+ BIP by an international student team.

## Tech stack
- ASP.NET Core MVC, .NET 10, C#, Razor views, Bootstrap 5 (already in wwwroot/lib)
- Entity Framework Core with SQL Server: LocalDB on Windows, SQL Server in Docker on a Mac
- ASP.NET Core Identity (IdentityUser), no e-mail confirmation
- Models: Project, Skill, Pledge (many-to-many Project–Skill through the table ProjectSkills)
- Data/ApplicationDbContext.cs, Data/DbSeeder.cs (demo data, runs only in Development)

## Rules
- Work only on the user story of this session. Do not change files the story does not need.
- Before changing code, show a short plan (files and steps) and wait for my OK.
- Keep the existing style: primary constructors in controllers, async EF Core calls,
  AsNoTracking for read-only queries, Bootstrap classes in views, short comments in English.
- Forms use view models in the folder ViewModels – never bind an entity directly (overposting).
- POST actions use [ValidateAntiForgeryToken]. Pages that change data use [Authorize].
- Only the owner of a project may edit or delete it: check OwnerId in the action and return Forbid().
- Change the database model only when the story says so. Then create ONE migration with a clear
  name in Data/Migrations and tell me the command to apply it. Never edit old migrations.
- Never write passwords or real connection strings into any file. Mac connection strings go into
  .NET user secrets.
- All texts in the app and in the code are in English.
- After the changes: run dotnet build and fix all errors, then tell me how to test every
  acceptance criterion in the browser, and suggest a commit message. If the session was started
  from an issue, end the commit message with "Fixes #<issue number>".

Do not change any other file. Show me the file when you are done.
```

---

## 1. Check the setup

```text
This repository is our team copy of the SkillPledge starter project (ASP.NET Core MVC, .NET 10,
EF Core, SQL Server, Identity). Sprint 1 goal: the app runs on every team computer.

Do not change any code. Do this:
1. Read Program.cs, appsettings.json, Data/ApplicationDbContext.cs, Data/DbSeeder.cs and the
   folder Data/Migrations. Explain to me in 5–8 short points how the app starts, how it creates
   the database and when the demo data is added.
2. Check that the migrations match the models (Project, Skill, Pledge). Tell me if anything is missing.
3. In README.md add (or update) a section "How to run" with two short parts:
   - Windows lab computer: open the .slnx in Visual Studio 2026, press F5, LocalDB is used.
     Mention that LocalDB needs the Visual Studio workload "Data storage and processing".
   - Mac: SQL Server in Docker and .NET user secrets, with the dotnet user-secrets commands
     for zsh (single quotes around the connection string, the password written as [PASSWORD]).
   Add a small table "Common problems" (cannot connect, tables missing, port already in use).
4. Run dotnet build and tell me the result.
Only README.md may change.
```

---

## 2. US1 · Register and log in

```text
Implement user story US1 in our ASP.NET Core MVC app SkillPledge.

User story: As a student, I want to register and log in, so that my projects and pledges
are linked to me.

Acceptance criteria:
- Given I am not registered, when I register with my e-mail and a password,
  then I am logged in at once (no e-mail confirmation) and see "Hello, <my e-mail>" in the menu.
- Given I am registered, when I log in with a wrong password, then I see an error message
  and stay logged out.
- Given I am logged in, when I click Logout, then I am logged out and see Login and Register again.

The project already uses ASP.NET Core Identity with the default UI (Areas/Identity,
Views/Shared/_LoginPartial.cshtml, Program.cs). First check which criteria are already met
and explain how you checked. Then make only the smallest changes for the missing ones.
Do not scaffold the Identity pages and do not change the database model.
Also tell me the two demo accounts from Data/DbSeeder.cs that we can use for testing.
```

---

## 3. US3 · Browse open projects

```text
Implement user story US3 in our ASP.NET Core MVC app SkillPledge.

User story: As a student, I want to browse open projects, so that I find one where my skills are useful.

Acceptance criteria:
- Given there are open projects, when I open Projects, then I see each project's title, owner,
  deadline and needed skills, newest first.
- Given I am on the list, when I click a project, then I see its description and who has
  pledged which skill, with the hours.
- Given there are no projects yet, when I open Projects, then I see "No projects found" – not an error.

Work in Controllers/ProjectsController.cs, Views/Projects/Index.cshtml and
Views/Projects/Details.cshtml. Some of this may already exist – first compare the code with
every criterion and tell me what is missing. Then change only what is needed.
Keep the cards with Bootstrap 5 and the partial _StatusBadge.
Also make sure a wrong id (for example /Projects/Details/9999) returns 404 and not an error page.
Do not change the database model.
```

---

## 4. Team README

```text
Update README.md in the root of this repository for our BIP team. Keep the section
"How to run" if it exists. Add these sections in English, short and clear:

1. "SkillPledge" – the idea in two sentences: students post projects that need skills,
   and students from other fields back them with knowledge and time instead of money.
2. "Our product goal" – one sentence.
3. "Team" – a table with the columns Name, University, Study field, Role (Product owner,
   Developer, UX & design, Business & pitch) and 6 empty rows for us to fill in.
   Add a line: "Scrum Master (all teams): Ena Matanović, EFOS".
4. "Backlog" – a table of our user stories US1–US8 with MoSCoW and sprint:
   US1 Register and log in (Must, S1), US2 Post a project (Must, S2), US3 Browse open projects
   (Must, S1), US4 Edit or delete my project (Must, S2), US5 Offer knowledge – pledge (Should, S2),
   US6 Skills covered progress (Should, S2), US7 Search by skill (Could, S3),
   US8 My projects and pledges (Could, S3). Won't have this time: money payments, chat,
   mobile app, ratings.
5. "Where we used AI" – an empty list for us to fill in during the week.
Only README.md may change.
```

---

## B. Plan B – start from an empty project

Use this **only** if your team has an empty ASP.NET Core MVC project (template *ASP.NET Core Web App (Model-View-Controller)*, authentication *Individual Accounts*) instead of the starter project.

```text
This repository contains a new ASP.NET Core MVC project (.NET 10) created from the Visual Studio
template with Individual Accounts (Identity, EF Core, SQL Server LocalDB).
Turn it into the foundation of our app SkillPledge. Show me a plan first and wait for my OK.

1. Models (folder Models):
   - Project: Id, Title (required, max 120), Description (required, max 2000), Deadline (date),
     Status (enum ProjectStatus: Open, InProgress, Completed; default Open, stored as text),
     CreatedAt (UTC now), OwnerId (required) + Owner (IdentityUser), SkillsNeeded (List<Skill>),
     Pledges (List<Pledge>).
   - Skill: Id, Name (required, max 60, unique), Projects.
   - Pledge: Id, ProjectId, UserId (+ User), SkillId, Hours (1–200), Message (optional, max 500),
     CreatedAt.
2. ApplicationDbContext: DbSets, many-to-many Project–Skill with the table ProjectSkills,
   delete a project → its pledges are deleted (Cascade); users and skills in use cannot be
   deleted (Restrict).
3. One migration called AddSkillPledgeDomain in Data/Migrations.
4. Data/DbSeeder.cs: applies migrations and, only when the database is empty, adds 12 skills
   (Marketing, Business plan, Graphic design, UX design, Web development, Mobile development,
   Data analysis, Financial planning, Legal advice, Social media, Photography & video,
   Copywriting), 2 demo users and 4 realistic projects from different study fields with 2 pledges.
   Call it from Program.cs only in Development. Set RequireConfirmedAccount = false.
5. ProjectsController with Index (cards, newest first) and Details, a partial _StatusBadge,
   and a "Projects" link in the menu.
Run dotnet build at the end and tell me how to create the database and test the pages.
```

---

*AI is your pair programmer, not your replacement: if you cannot explain a changed line in the review, it does not go into main.*
