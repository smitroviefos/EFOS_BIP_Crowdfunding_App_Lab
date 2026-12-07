# PROMPTS_READY.md – Sprint 2

**Ready-to-use prompts** for **Coding Sprint 2** of SkillPledge: CRUD for projects, pledges of knowledge and working in parallel with Git. Every prompt already contains the code it needs – **copy the whole block and paste it**, nothing to fill in.

Use them with **Claude, ChatGPT or Gemini** in the browser or with **GitHub Copilot Chat** in your IDE.

> **How to use these prompts**
> 1. Click the copy button of a block, paste it into the AI chat, press Enter. Start a **new chat** for each prompt.
> 2. Go in order and ask for **one feature per prompt**. Run it, test it, commit, then take the next prompt.
> 3. The code inside the prompts is the **end of Sprint 1** plus, for later prompts, the **reference solution of the earlier prompts** (marked in the prompt). If your team's code is very different, use **PROMPTS.md** instead and paste your own version.
> 4. The debugging prompts make the AI ask you questions. The only thing you may need to paste then is the **error message** – the AI will tell you when.
> 5. **Never paste passwords** or real connection strings.
> 6. Read the answer before you paste any code. If you cannot explain it, ask the AI to explain it.

---

## 1. CRUD for projects

### 1.1 Create – with validation

```text
Context: ASP.NET Core MVC, .NET 10, EF Core, SQL Server, ASP.NET Core Identity, Bootstrap 5.
Our app SkillPledge lets students back projects with knowledge instead of money.
Here is our current code:

--- File: Models/Project.cs ---
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Identity;

namespace SkillPledge.Models;

/// <summary>
/// A student project that asks the crowd for knowledge instead of money.
/// </summary>
public class Project
{
    public int Id { get; set; }

    [Required]
    [StringLength(120)]
    public string Title { get; set; } = string.Empty;

    [Required]
    [StringLength(2000)]
    public string Description { get; set; } = string.Empty;

    [DataType(DataType.Date)]
    public DateTime Deadline { get; set; }

    public ProjectStatus Status { get; set; } = ProjectStatus.Open;

    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;

    // The student who posted the project
    [Required]
    public string OwnerId { get; set; } = string.Empty;
    public IdentityUser? Owner { get; set; }

    // Skills the project is looking for (many-to-many, table ProjectSkills)
    public ICollection<Skill> SkillsNeeded { get; set; } = new List<Skill>();

    // Offers of knowledge from other students
    public ICollection<Pledge> Pledges { get; set; } = new List<Pledge>();
}

public enum ProjectStatus
{
    Open,
    InProgress,
    Completed
}
--- End of file ---

--- File: Models/Skill.cs ---
using System.ComponentModel.DataAnnotations;

namespace SkillPledge.Models;

/// <summary>
/// A skill that a project can need and a student can offer,
/// for example Marketing, UX design or Web development.
/// </summary>
public class Skill
{
    public int Id { get; set; }

    [Required]
    [StringLength(60)]
    public string Name { get; set; } = string.Empty;

    // Projects that need this skill (many-to-many, table ProjectSkills)
    public ICollection<Project> Projects { get; set; } = new List<Project>();
}
--- End of file ---

--- File: Controllers/ProjectsController.cs ---
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using SkillPledge.Data;

namespace SkillPledge.Controllers;

/// <summary>
/// Sprint 1: the "R" in CRUD – list and view projects.
/// Create, Edit and Delete follow in Sprint 2.
/// </summary>
public class ProjectsController(ApplicationDbContext db) : Controller
{
    // GET: /Projects
    public async Task<IActionResult> Index()
    {
        var projects = await db.Projects
            .AsNoTracking()
            .Include(p => p.Owner)
            .Include(p => p.SkillsNeeded)
            .Include(p => p.Pledges)
            .OrderByDescending(p => p.CreatedAt)
            .ThenByDescending(p => p.Id)
            .ToListAsync();

        return View(projects);
    }

    // GET: /Projects/Details/5
    public async Task<IActionResult> Details(int? id)
    {
        if (id is null)
        {
            return NotFound();
        }

        var project = await db.Projects
            .AsNoTracking()
            .Include(p => p.Owner)
            .Include(p => p.SkillsNeeded)
            .Include(p => p.Pledges).ThenInclude(pl => pl.User)
            .Include(p => p.Pledges).ThenInclude(pl => pl.Skill)
            .FirstOrDefaultAsync(p => p.Id == id);

        if (project is null)
        {
            return NotFound();
        }

        return View(project);
    }
}
--- End of file ---

--- File: Views/Projects/Index.cshtml ---
@model IEnumerable<Project>
@{
    ViewData["Title"] = "Projects";
}

<div class="d-flex justify-content-between align-items-end mb-4">
    <div>
        <h1 class="mb-1">Projects looking for skills</h1>
        <p class="text-muted mb-0">Back a project with your knowledge – not with money.</p>
    </div>
</div>

@if (!Model.Any())
{
    <div class="alert alert-info">No projects yet. Be the first to post one!</div>
}
else
{
    <div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4">
        @foreach (var project in Model)
        {
            <div class="col">
                <div class="card h-100 shadow-sm project-card">
                    <div class="card-body d-flex flex-column">
                        <div class="d-flex justify-content-between align-items-start mb-2">
                            <h5 class="card-title mb-0">@project.Title</h5>
                            <partial name="_StatusBadge" model="project.Status" />
                        </div>
                        <p class="card-text text-muted small mb-2">
                            by @(project.Owner?.UserName ?? "unknown") · deadline @project.Deadline.ToString("d MMM yyyy")
                        </p>
                        <p class="card-text">@project.Description</p>

                        <div class="mt-auto">
                            <p class="small fw-semibold mb-1">Skills needed</p>
                            <div class="mb-3">
                                @foreach (var skill in project.SkillsNeeded.OrderBy(s => s.Name))
                                {
                                    <span class="skill-chip">@skill.Name</span>
                                }
                            </div>
                            <div class="d-flex justify-content-between align-items-center">
                                <span class="small text-muted">@project.Pledges.Count pledge(s)</span>
                                <a asp-action="Details" asp-route-id="@project.Id" class="btn btn-sm btn-primary">View project</a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        }
    </div>
}
--- End of file ---

--- File: Views/_ViewImports.cshtml ---
@using SkillPledge
@using SkillPledge.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
--- End of file ---

User story: As a student, I want to post a project with the skills it needs,
so that students from other fields can offer help.
Done when: title, description and at least one skill are required, the deadline is in
the future, only logged-in users can post, and the project appears in the list as "Open".

First give me a plan in steps. Then write:
1. a view model ViewModels/ProjectFormViewModel.cs for the form (with a list of selected skill ids
   and a list of all skills for checkboxes),
2. the Create action (GET and POST) in ProjectsController – the owner is the logged-in user,
3. Views/Projects/Create.cshtml with the skills as checkboxes,
4. a "+ Post a project" button on the projects list, only for logged-in users.
Use the view model, not the entity, and explain why (overposting).
Tell me which using lines or _ViewImports lines I need.
```

### 1.2 Edit and Delete – in the same style

```text
Context: ASP.NET Core MVC, .NET 10, EF Core, ASP.NET Core Identity – our app SkillPledge.
Here is our working Create action (reference solution of Sprint 2), its view model and its views:

--- File: ViewModels/ProjectFormViewModel.cs ---
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding.Validation;
using Microsoft.AspNetCore.Mvc.Rendering;
using SkillPledge.Models;

namespace SkillPledge.ViewModels;

/// <summary>
/// The data of the Create and Edit project forms.
/// A view model only contains the fields the form may change – this protects
/// fields such as OwnerId or CreatedAt from being changed by a user (overposting).
/// </summary>
public class ProjectFormViewModel
{
    public int Id { get; set; }

    [Required]
    [StringLength(120)]
    [Display(Name = "Project title")]
    public string Title { get; set; } = string.Empty;

    [Required]
    [StringLength(2000)]
    [Display(Name = "Description")]
    public string Description { get; set; } = string.Empty;

    [Required]
    [DataType(DataType.Date)]
    [Display(Name = "Deadline")]
    public DateTime? Deadline { get; set; }

    [Display(Name = "Status")]
    public ProjectStatus Status { get; set; } = ProjectStatus.Open;

    [Display(Name = "Skills needed")]
    public List<int> SelectedSkillIds { get; set; } = new();

    // Filled by the controller to show the checkboxes – not sent by the form
    [ValidateNever]
    public List<SelectListItem> AvailableSkills { get; set; } = new();
}
--- End of file ---

--- File: Controllers/ProjectsController.cs (with Create, without Edit/Delete) ---
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.EntityFrameworkCore;
using SkillPledge.Data;
using SkillPledge.Models;
using SkillPledge.ViewModels;

namespace SkillPledge.Controllers;

/// <summary>
/// Sprint 2: full CRUD for projects.
/// Everyone can browse projects; only logged-in users can post one,
/// and only the owner can edit or delete it.
/// </summary>
public class ProjectsController(ApplicationDbContext db, UserManager<IdentityUser> userManager) : Controller
{
    // GET: /Projects?skillId=3&search=game
    public async Task<IActionResult> Index(int? skillId, string? search)
    {
        IQueryable<Project> query = db.Projects
            .AsNoTracking()
            .Include(p => p.Owner)
            .Include(p => p.SkillsNeeded)
            .Include(p => p.Pledges);

        if (skillId is not null)
        {
            query = query.Where(p => p.SkillsNeeded.Any(s => s.Id == skillId));
        }

        if (!string.IsNullOrWhiteSpace(search))
        {
            var term = search.Trim();
            query = query.Where(p => p.Title.Contains(term) || p.Description.Contains(term));
        }

        var projects = await query
            .OrderByDescending(p => p.CreatedAt)
            .ThenByDescending(p => p.Id)
            .ToListAsync();

        var skills = await db.Skills.AsNoTracking().OrderBy(s => s.Name).ToListAsync();
        ViewData["Skills"] = new SelectList(skills, nameof(Skill.Id), nameof(Skill.Name), skillId);
        ViewData["Search"] = search;

        return View(projects);
    }

    // GET: /Projects/Details/5
    public async Task<IActionResult> Details(int? id)
    {
        if (id is null)
        {
            return NotFound();
        }

        var project = await db.Projects
            .AsNoTracking()
            .Include(p => p.Owner)
            .Include(p => p.SkillsNeeded)
            .Include(p => p.Pledges).ThenInclude(pl => pl.User)
            .Include(p => p.Pledges).ThenInclude(pl => pl.Skill)
            .FirstOrDefaultAsync(p => p.Id == id);

        if (project is null)
        {
            return NotFound();
        }

        ViewData["CurrentUserId"] = userManager.GetUserId(User);
        return View(project);
    }

    // GET: /Projects/Create
    [Authorize]
    public async Task<IActionResult> Create()
    {
        var form = new ProjectFormViewModel
        {
            Deadline = DateTime.Today.AddDays(30),
            AvailableSkills = await SkillOptionsAsync([])
        };
        return View(form);
    }

    // POST: /Projects/Create
    [HttpPost]
    [Authorize]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Create(ProjectFormViewModel form)
    {
        ValidateForm(form, isNew: true);
        if (!ModelState.IsValid)
        {
            form.AvailableSkills = await SkillOptionsAsync(form.SelectedSkillIds);
            return View(form);
        }

        var skills = await db.Skills.Where(s => form.SelectedSkillIds.Contains(s.Id)).ToListAsync();

        var project = new Project
        {
            Title = form.Title.Trim(),
            Description = form.Description.Trim(),
            Deadline = form.Deadline!.Value.Date,
            Status = ProjectStatus.Open,
            OwnerId = userManager.GetUserId(User)!,
            SkillsNeeded = skills
        };

        db.Projects.Add(project);
        await db.SaveChangesAsync();

        TempData["Message"] = "Your project was posted.";
        return RedirectToAction(nameof(Details), new { id = project.Id });
    }

    // Rules that data annotations cannot express
    private void ValidateForm(ProjectFormViewModel form, bool isNew)
    {
        if (form.SelectedSkillIds.Count == 0)
        {
            ModelState.AddModelError(nameof(form.SelectedSkillIds), "Choose at least one skill your project needs.");
        }

        if (isNew && form.Deadline is not null && form.Deadline.Value.Date <= DateTime.Today)
        {
            ModelState.AddModelError(nameof(form.Deadline), "The deadline must be in the future.");
        }
    }

    private async Task<List<SelectListItem>> SkillOptionsAsync(IEnumerable<int> selectedIds)
    {
        var selected = selectedIds.ToHashSet();
        var skills = await db.Skills.AsNoTracking().OrderBy(s => s.Name).ToListAsync();
        return skills
            .Select(s => new SelectListItem(s.Name, s.Id.ToString(), selected.Contains(s.Id)))
            .ToList();
    }
}
--- End of file ---

--- File: Views/Projects/Create.cshtml ---
@model ProjectFormViewModel
@{
    ViewData["Title"] = "Post a project";
}

<h1>Post a project</h1>
<p class="text-muted">Describe your idea and choose the skills you are missing.</p>

<div class="row">
    <div class="col-lg-8">
        <form asp-action="Create" method="post">
            <partial name="_ProjectForm" model="Model" />

            <button type="submit" class="btn btn-primary">Post project</button>
            <a asp-action="Index" class="btn btn-outline-secondary">Cancel</a>
        </form>
    </div>
</div>

@section Scripts {
    <partial name="_ValidationScriptsPartial" />
}
--- End of file ---

--- File: Views/Projects/_ProjectForm.cshtml ---
@model ProjectFormViewModel

<div asp-validation-summary="ModelOnly" class="alert alert-danger" role="alert"></div>

<div class="mb-3">
    <label asp-for="Title" class="form-label fw-semibold"></label>
    <input asp-for="Title" class="form-control" placeholder="e.g. Pixel Rangers – a 2D platformer game" />
    <span asp-validation-for="Title" class="text-danger"></span>
</div>

<div class="mb-3">
    <label asp-for="Description" class="form-label fw-semibold"></label>
    <textarea asp-for="Description" class="form-control" rows="5"
              placeholder="What are you building, and what help do you need?"></textarea>
    <span asp-validation-for="Description" class="text-danger"></span>
</div>

<div class="row">
    <div class="col-md-6 mb-3">
        <label asp-for="Deadline" class="form-label fw-semibold"></label>
        <input asp-for="Deadline" class="form-control" />
        <span asp-validation-for="Deadline" class="text-danger"></span>
    </div>

    @if (ViewData["ShowStatus"] is true)
    {
        <div class="col-md-6 mb-3">
            <label asp-for="Status" class="form-label fw-semibold"></label>
            <select asp-for="Status" asp-items="Html.GetEnumSelectList<ProjectStatus>()" class="form-select"></select>
        </div>
    }
</div>

<fieldset class="mb-4">
    <legend class="form-label fw-semibold fs-6">Skills needed</legend>
    <div class="row row-cols-2 row-cols-md-3 g-2">
        @foreach (var skill in Model.AvailableSkills)
        {
            <div class="col">
                <div class="form-check">
                    <input class="form-check-input" type="checkbox" name="SelectedSkillIds"
                           value="@skill.Value" id="skill-@skill.Value" checked="@skill.Selected" />
                    <label class="form-check-label" for="skill-@skill.Value">@skill.Text</label>
                </div>
            </div>
        }
    </div>
    <span asp-validation-for="SelectedSkillIds" class="text-danger"></span>
</fieldset>
--- End of file ---

--- File: Views/Projects/Details.cshtml ---
@model Project
@{
    ViewData["Title"] = Model.Title;
}

<nav aria-label="breadcrumb">
    <ol class="breadcrumb">
        <li class="breadcrumb-item"><a asp-action="Index">Projects</a></li>
        <li class="breadcrumb-item active" aria-current="page">@Model.Title</li>
    </ol>
</nav>

<div class="d-flex align-items-center gap-3 mb-2">
    <h1 class="mb-0">@Model.Title</h1>
    <partial name="_StatusBadge" model="Model.Status" />
</div>
<p class="text-muted">
    Posted by @(Model.Owner?.UserName ?? "unknown") on @Model.CreatedAt.ToLocalTime().ToString("d MMM yyyy")
    · Deadline @Model.Deadline.ToString("d MMM yyyy")
</p>

<div class="row g-4">
    <div class="col-lg-8">
        <h4>About the project</h4>
        <p>@Model.Description</p>

        <h4 class="mt-4">Pledges</h4>
        @if (!Model.Pledges.Any())
        {
            <p class="text-muted">No pledges yet.</p>
        }
        else
        {
            <table class="table align-middle">
                <thead>
                <tr>
                    <th>Student</th>
                    <th>Skill</th>
                    <th class="text-end">Hours</th>
                    <th>Message</th>
                </tr>
                </thead>
                <tbody>
                @foreach (var pledge in Model.Pledges.OrderByDescending(p => p.CreatedAt))
                {
                    <tr>
                        <td>@pledge.User?.UserName</td>
                        <td><span class="skill-chip">@pledge.Skill?.Name</span></td>
                        <td class="text-end">@pledge.Hours</td>
                        <td>@pledge.Message</td>
                    </tr>
                }
                </tbody>
            </table>
        }
    </div>

    <div class="col-lg-4">
        <div class="card shadow-sm">
            <div class="card-body">
                <h5 class="card-title">Skills needed</h5>
                @foreach (var skill in Model.SkillsNeeded.OrderBy(s => s.Name))
                {
                    <span class="skill-chip">@skill.Name</span>
                }
            </div>
        </div>
    </div>
</div>

<a asp-action="Index" class="btn btn-outline-secondary mt-4">← Back to projects</a>
--- End of file ---

In the same style, write:
1. an Edit action (GET and POST) that also lets the owner change the status
   (the partial _ProjectForm shows the status field when ViewData["ShowStatus"] is true),
2. a Delete action with a confirmation page (Views/Projects/Delete.cshtml),
3. Edit and Delete buttons on the details page.
Only the owner of a project may edit or delete it – other users get "Access denied" (Forbid()).
Do not change the existing code. Explain each action in two lines.
```

### 1.3 Many-to-many: choose skills with checkboxes

```text
In our ASP.NET Core MVC app SkillPledge (.NET 10, EF Core) a project needs many skills
and a skill can be needed by many projects (EF Core many-to-many, table ProjectSkills).

--- File: Models/Project.cs ---
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Identity;

namespace SkillPledge.Models;

/// <summary>
/// A student project that asks the crowd for knowledge instead of money.
/// </summary>
public class Project
{
    public int Id { get; set; }

    [Required]
    [StringLength(120)]
    public string Title { get; set; } = string.Empty;

    [Required]
    [StringLength(2000)]
    public string Description { get; set; } = string.Empty;

    [DataType(DataType.Date)]
    public DateTime Deadline { get; set; }

    public ProjectStatus Status { get; set; } = ProjectStatus.Open;

    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;

    // The student who posted the project
    [Required]
    public string OwnerId { get; set; } = string.Empty;
    public IdentityUser? Owner { get; set; }

    // Skills the project is looking for (many-to-many, table ProjectSkills)
    public ICollection<Skill> SkillsNeeded { get; set; } = new List<Skill>();

    // Offers of knowledge from other students
    public ICollection<Pledge> Pledges { get; set; } = new List<Pledge>();
}

public enum ProjectStatus
{
    Open,
    InProgress,
    Completed
}
--- End of file ---

--- File: Models/Skill.cs ---
using System.ComponentModel.DataAnnotations;

namespace SkillPledge.Models;

/// <summary>
/// A skill that a project can need and a student can offer,
/// for example Marketing, UX design or Web development.
/// </summary>
public class Skill
{
    public int Id { get; set; }

    [Required]
    [StringLength(60)]
    public string Name { get; set; } = string.Empty;

    // Projects that need this skill (many-to-many, table ProjectSkills)
    public ICollection<Project> Projects { get; set; } = new List<Project>();
}
--- End of file ---

--- File: Data/ApplicationDbContext.cs ---
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;
using SkillPledge.Models;

namespace SkillPledge.Data;

public class ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) : IdentityDbContext(options)
{
    public DbSet<Project> Projects => Set<Project>();
    public DbSet<Skill> Skills => Set<Skill>();
    public DbSet<Pledge> Pledges => Set<Pledge>();

    protected override void OnModelCreating(ModelBuilder builder)
    {
        // Keep this call first: it configures the ASP.NET Core Identity tables
        base.OnModelCreating(builder);

        builder.Entity<Skill>()
            .HasIndex(s => s.Name)
            .IsUnique();

        builder.Entity<Project>(project =>
        {
            // Store the status as readable text (Open, InProgress, Completed)
            project.Property(p => p.Status)
                .HasConversion<string>()
                .HasMaxLength(20);

            // A user cannot be deleted while they still own projects
            project.HasOne(p => p.Owner)
                .WithMany()
                .HasForeignKey(p => p.OwnerId)
                .OnDelete(DeleteBehavior.Restrict);

            // Many-to-many: a project needs many skills, a skill appears in many projects
            project.HasMany(p => p.SkillsNeeded)
                .WithMany(s => s.Projects)
                .UsingEntity(join => join.ToTable("ProjectSkills"));
        });

        builder.Entity<Pledge>(pledge =>
        {
            // Deleting a project also deletes its pledges
            pledge.HasOne(p => p.Project)
                .WithMany(p => p.Pledges)
                .HasForeignKey(p => p.ProjectId)
                .OnDelete(DeleteBehavior.Cascade);

            pledge.HasOne(p => p.User)
                .WithMany()
                .HasForeignKey(p => p.UserId)
                .OnDelete(DeleteBehavior.Restrict);

            pledge.HasOne(p => p.Skill)
                .WithMany()
                .HasForeignKey(p => p.SkillId)
                .OnDelete(DeleteBehavior.Restrict);
        });
    }
}
--- End of file ---

--- File: ViewModels/ProjectFormViewModel.cs ---
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding.Validation;
using Microsoft.AspNetCore.Mvc.Rendering;
using SkillPledge.Models;

namespace SkillPledge.ViewModels;

/// <summary>
/// The data of the Create and Edit project forms.
/// A view model only contains the fields the form may change – this protects
/// fields such as OwnerId or CreatedAt from being changed by a user (overposting).
/// </summary>
public class ProjectFormViewModel
{
    public int Id { get; set; }

    [Required]
    [StringLength(120)]
    [Display(Name = "Project title")]
    public string Title { get; set; } = string.Empty;

    [Required]
    [StringLength(2000)]
    [Display(Name = "Description")]
    public string Description { get; set; } = string.Empty;

    [Required]
    [DataType(DataType.Date)]
    [Display(Name = "Deadline")]
    public DateTime? Deadline { get; set; }

    [Display(Name = "Status")]
    public ProjectStatus Status { get; set; } = ProjectStatus.Open;

    [Display(Name = "Skills needed")]
    public List<int> SelectedSkillIds { get; set; } = new();

    // Filled by the controller to show the checkboxes – not sent by the form
    [ValidateNever]
    public List<SelectListItem> AvailableSkills { get; set; } = new();
}
--- End of file ---

Show me how to:
1. display all skills as checkboxes in the Create and Edit forms,
2. save the selected skills when a project is created,
3. update the selection when a project is edited (add new, remove unticked).
Keep it simple and explain the EF Core part (why the project must be loaded with Include
before the skills are changed).
```

### 1.4 Only the owner can change a project

```text
In our ASP.NET Core MVC app SkillPledge with Identity, every Project has an OwnerId.
Here is our ProjectsController and the details view (reference solution of Sprint 2):

--- File: Controllers/ProjectsController.cs ---
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.EntityFrameworkCore;
using SkillPledge.Data;
using SkillPledge.Models;
using SkillPledge.ViewModels;

namespace SkillPledge.Controllers;

/// <summary>
/// Sprint 2: full CRUD for projects.
/// Everyone can browse projects; only logged-in users can post one,
/// and only the owner can edit or delete it.
/// </summary>
public class ProjectsController(ApplicationDbContext db, UserManager<IdentityUser> userManager) : Controller
{
    // GET: /Projects?skillId=3&search=game
    public async Task<IActionResult> Index(int? skillId, string? search)
    {
        IQueryable<Project> query = db.Projects
            .AsNoTracking()
            .Include(p => p.Owner)
            .Include(p => p.SkillsNeeded)
            .Include(p => p.Pledges);

        if (skillId is not null)
        {
            query = query.Where(p => p.SkillsNeeded.Any(s => s.Id == skillId));
        }

        if (!string.IsNullOrWhiteSpace(search))
        {
            var term = search.Trim();
            query = query.Where(p => p.Title.Contains(term) || p.Description.Contains(term));
        }

        var projects = await query
            .OrderByDescending(p => p.CreatedAt)
            .ThenByDescending(p => p.Id)
            .ToListAsync();

        var skills = await db.Skills.AsNoTracking().OrderBy(s => s.Name).ToListAsync();
        ViewData["Skills"] = new SelectList(skills, nameof(Skill.Id), nameof(Skill.Name), skillId);
        ViewData["Search"] = search;

        return View(projects);
    }

    // GET: /Projects/Details/5
    public async Task<IActionResult> Details(int? id)
    {
        if (id is null)
        {
            return NotFound();
        }

        var project = await db.Projects
            .AsNoTracking()
            .Include(p => p.Owner)
            .Include(p => p.SkillsNeeded)
            .Include(p => p.Pledges).ThenInclude(pl => pl.User)
            .Include(p => p.Pledges).ThenInclude(pl => pl.Skill)
            .FirstOrDefaultAsync(p => p.Id == id);

        if (project is null)
        {
            return NotFound();
        }

        ViewData["CurrentUserId"] = userManager.GetUserId(User);
        return View(project);
    }

    // GET: /Projects/Create
    [Authorize]
    public async Task<IActionResult> Create()
    {
        var form = new ProjectFormViewModel
        {
            Deadline = DateTime.Today.AddDays(30),
            AvailableSkills = await SkillOptionsAsync([])
        };
        return View(form);
    }

    // POST: /Projects/Create
    [HttpPost]
    [Authorize]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Create(ProjectFormViewModel form)
    {
        ValidateForm(form, isNew: true);
        if (!ModelState.IsValid)
        {
            form.AvailableSkills = await SkillOptionsAsync(form.SelectedSkillIds);
            return View(form);
        }

        var skills = await db.Skills.Where(s => form.SelectedSkillIds.Contains(s.Id)).ToListAsync();

        var project = new Project
        {
            Title = form.Title.Trim(),
            Description = form.Description.Trim(),
            Deadline = form.Deadline!.Value.Date,
            Status = ProjectStatus.Open,
            OwnerId = userManager.GetUserId(User)!,
            SkillsNeeded = skills
        };

        db.Projects.Add(project);
        await db.SaveChangesAsync();

        TempData["Message"] = "Your project was posted.";
        return RedirectToAction(nameof(Details), new { id = project.Id });
    }

    // GET: /Projects/Edit/5
    [Authorize]
    public async Task<IActionResult> Edit(int? id)
    {
        if (id is null)
        {
            return NotFound();
        }

        var project = await db.Projects
            .AsNoTracking()
            .Include(p => p.SkillsNeeded)
            .FirstOrDefaultAsync(p => p.Id == id);

        if (project is null)
        {
            return NotFound();
        }

        if (!IsOwner(project))
        {
            return Forbid();
        }

        var selected = project.SkillsNeeded.Select(s => s.Id).ToList();
        var form = new ProjectFormViewModel
        {
            Id = project.Id,
            Title = project.Title,
            Description = project.Description,
            Deadline = project.Deadline,
            Status = project.Status,
            SelectedSkillIds = selected,
            AvailableSkills = await SkillOptionsAsync(selected)
        };
        return View(form);
    }

    // POST: /Projects/Edit/5
    [HttpPost]
    [Authorize]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Edit(int id, ProjectFormViewModel form)
    {
        if (id != form.Id)
        {
            return NotFound();
        }

        var project = await db.Projects
            .Include(p => p.SkillsNeeded)
            .FirstOrDefaultAsync(p => p.Id == id);

        if (project is null)
        {
            return NotFound();
        }

        if (!IsOwner(project))
        {
            return Forbid();
        }

        ValidateForm(form, isNew: false);
        if (!ModelState.IsValid)
        {
            form.AvailableSkills = await SkillOptionsAsync(form.SelectedSkillIds);
            return View(form);
        }

        project.Title = form.Title.Trim();
        project.Description = form.Description.Trim();
        project.Deadline = form.Deadline!.Value.Date;
        project.Status = form.Status;

        // Replace the list of needed skills with the new selection
        var skills = await db.Skills.Where(s => form.SelectedSkillIds.Contains(s.Id)).ToListAsync();
        project.SkillsNeeded.Clear();
        foreach (var skill in skills)
        {
            project.SkillsNeeded.Add(skill);
        }

        await db.SaveChangesAsync();

        TempData["Message"] = "Your changes were saved.";
        return RedirectToAction(nameof(Details), new { id = project.Id });
    }

    // GET: /Projects/Delete/5
    [Authorize]
    public async Task<IActionResult> Delete(int? id)
    {
        if (id is null)
        {
            return NotFound();
        }

        var project = await db.Projects
            .AsNoTracking()
            .Include(p => p.Pledges)
            .FirstOrDefaultAsync(p => p.Id == id);

        if (project is null)
        {
            return NotFound();
        }

        if (!IsOwner(project))
        {
            return Forbid();
        }

        return View(project);
    }

    // POST: /Projects/Delete/5
    [HttpPost]
    [ActionName("Delete")]
    [Authorize]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> DeleteConfirmed(int id)
    {
        var project = await db.Projects.FindAsync(id);
        if (project is null)
        {
            return NotFound();
        }

        if (!IsOwner(project))
        {
            return Forbid();
        }

        // Its pledges and skill links are deleted too (cascade delete)
        db.Projects.Remove(project);
        await db.SaveChangesAsync();

        TempData["Message"] = $"The project \"{project.Title}\" was deleted.";
        return RedirectToAction(nameof(Index));
    }

    private bool IsOwner(Project project) => project.OwnerId == userManager.GetUserId(User);

    // Rules that data annotations cannot express
    private void ValidateForm(ProjectFormViewModel form, bool isNew)
    {
        if (form.SelectedSkillIds.Count == 0)
        {
            ModelState.AddModelError(nameof(form.SelectedSkillIds), "Choose at least one skill your project needs.");
        }

        if (isNew && form.Deadline is not null && form.Deadline.Value.Date <= DateTime.Today)
        {
            ModelState.AddModelError(nameof(form.Deadline), "The deadline must be in the future.");
        }
    }

    private async Task<List<SelectListItem>> SkillOptionsAsync(IEnumerable<int> selectedIds)
    {
        var selected = selectedIds.ToHashSet();
        var skills = await db.Skills.AsNoTracking().OrderBy(s => s.Name).ToListAsync();
        return skills
            .Select(s => new SelectListItem(s.Name, s.Id.ToString(), selected.Contains(s.Id)))
            .ToList();
    }
}
--- End of file ---

--- File: Views/Projects/Details.cshtml ---
@model Project
@{
    ViewData["Title"] = Model.Title;
    var currentUserId = ViewData["CurrentUserId"] as string;
    var isOwner = currentUserId is not null && currentUserId == Model.OwnerId;
    var canPledge = currentUserId is not null && !isOwner && Model.Status == ProjectStatus.Open;
}

<nav aria-label="breadcrumb">
    <ol class="breadcrumb">
        <li class="breadcrumb-item"><a asp-action="Index">Projects</a></li>
        <li class="breadcrumb-item active" aria-current="page">@Model.Title</li>
    </ol>
</nav>

<div class="d-flex flex-wrap align-items-center gap-3 mb-2">
    <h1 class="mb-0">@Model.Title</h1>
    <partial name="_StatusBadge" model="Model.Status" />
    @if (isOwner)
    {
        <div class="ms-auto d-flex gap-2">
            <a asp-action="Edit" asp-route-id="@Model.Id" class="btn btn-outline-primary btn-sm">Edit</a>
            <a asp-action="Delete" asp-route-id="@Model.Id" class="btn btn-outline-danger btn-sm">Delete</a>
        </div>
    }
</div>
<p class="text-muted">
    Posted by @(Model.Owner?.UserName ?? "unknown") on @Model.CreatedAt.ToLocalTime().ToString("d MMM yyyy")
    · Deadline @Model.Deadline.ToString("d MMM yyyy")
</p>

<div class="row g-4">
    <div class="col-lg-8">
        <h4>About the project</h4>
        <p>@Model.Description</p>

        <h4 class="mt-4">Pledges</h4>
        @if (!Model.Pledges.Any())
        {
            <p class="text-muted">No pledges yet – be the first to offer your knowledge.</p>
        }
        else
        {
            <table class="table align-middle">
                <thead>
                <tr>
                    <th>Student</th>
                    <th>Skill</th>
                    <th class="text-end">Hours</th>
                    <th>Message</th>
                    <th></th>
                </tr>
                </thead>
                <tbody>
                @foreach (var pledge in Model.Pledges.OrderByDescending(p => p.CreatedAt))
                {
                    <tr>
                        <td>@pledge.User?.UserName</td>
                        <td><span class="skill-chip">@pledge.Skill?.Name</span></td>
                        <td class="text-end">@pledge.Hours</td>
                        <td>@pledge.Message</td>
                        <td class="text-end">
                            @if (pledge.UserId == currentUserId)
                            {
                                <form asp-controller="Pledges" asp-action="Withdraw" asp-route-id="@pledge.Id" method="post"
                                      onsubmit="return confirm('Withdraw your pledge?');">
                                    <button type="submit" class="btn btn-link btn-sm text-danger p-0">Withdraw</button>
                                </form>
                            }
                        </td>
                    </tr>
                }
                </tbody>
            </table>
            <p class="small text-muted">
                Total: <strong>@Model.Pledges.Sum(p => p.Hours) hours</strong> of knowledge pledged.
            </p>
        }
    </div>

    <div class="col-lg-4">
        <div class="card shadow-sm">
            <div class="card-body">
                <h5 class="card-title">Skills needed</h5>
                <div class="mb-3">
                    @foreach (var skill in Model.SkillsNeeded.OrderBy(s => s.Name))
                    {
                        var covered = Model.Pledges.Any(p => p.SkillId == skill.Id);
                        <span class="skill-chip @(covered ? "covered" : "")">@(covered ? "✓ " : "")@skill.Name</span>
                    }
                </div>

                <partial name="_SkillsProgress" model="Model" />

                <div class="mt-3">
                    @if (canPledge)
                    {
                        <a asp-controller="Pledges" asp-action="Create" asp-route-projectId="@Model.Id"
                           class="btn btn-primary w-100">Offer your knowledge</a>
                    }
                    else if (currentUserId is null)
                    {
                        <a asp-area="Identity" asp-page="/Account/Login" class="btn btn-outline-primary w-100">Log in to offer your knowledge</a>
                    }
                    else if (isOwner)
                    {
                        <p class="small text-muted mb-0">This is your project. Share it so other students can back it.</p>
                    }
                    else
                    {
                        <p class="small text-muted mb-0">This project is not open for pledges.</p>
                    }
                </div>
            </div>
        </div>
    </div>
</div>

<a asp-action="Index" class="btn btn-outline-secondary mt-4">← Back to projects</a>
--- End of file ---

1. Explain the difference between [Authorize] and checking the owner inside the action.
2. Check every action: can a logged-in user who is NOT the owner edit or delete a project
   in any way, for example by typing the URL or sending a POST request? Explain how you checked.
3. Explain how the view hides the Edit/Delete buttons, and why hiding buttons alone is not enough.
```

---

## 2. Pledges – knowledge instead of money

### 2.1 Offer your knowledge

```text
Context: ASP.NET Core MVC, .NET 10, EF Core, ASP.NET Core Identity, Bootstrap 5 – our app SkillPledge.

--- File: Models/Project.cs ---
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Identity;

namespace SkillPledge.Models;

/// <summary>
/// A student project that asks the crowd for knowledge instead of money.
/// </summary>
public class Project
{
    public int Id { get; set; }

    [Required]
    [StringLength(120)]
    public string Title { get; set; } = string.Empty;

    [Required]
    [StringLength(2000)]
    public string Description { get; set; } = string.Empty;

    [DataType(DataType.Date)]
    public DateTime Deadline { get; set; }

    public ProjectStatus Status { get; set; } = ProjectStatus.Open;

    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;

    // The student who posted the project
    [Required]
    public string OwnerId { get; set; } = string.Empty;
    public IdentityUser? Owner { get; set; }

    // Skills the project is looking for (many-to-many, table ProjectSkills)
    public ICollection<Skill> SkillsNeeded { get; set; } = new List<Skill>();

    // Offers of knowledge from other students
    public ICollection<Pledge> Pledges { get; set; } = new List<Pledge>();
}

public enum ProjectStatus
{
    Open,
    InProgress,
    Completed
}
--- End of file ---

--- File: Models/Skill.cs ---
using System.ComponentModel.DataAnnotations;

namespace SkillPledge.Models;

/// <summary>
/// A skill that a project can need and a student can offer,
/// for example Marketing, UX design or Web development.
/// </summary>
public class Skill
{
    public int Id { get; set; }

    [Required]
    [StringLength(60)]
    public string Name { get; set; } = string.Empty;

    // Projects that need this skill (many-to-many, table ProjectSkills)
    public ICollection<Project> Projects { get; set; } = new List<Project>();
}
--- End of file ---

--- File: Models/Pledge.cs ---
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Identity;

namespace SkillPledge.Models;

/// <summary>
/// A pledge is our "currency": a student offers one skill and a number of hours to a project.
/// </summary>
public class Pledge
{
    public int Id { get; set; }

    public int ProjectId { get; set; }
    public Project? Project { get; set; }

    // The student who offers help
    [Required]
    public string UserId { get; set; } = string.Empty;
    public IdentityUser? User { get; set; }

    public int SkillId { get; set; }
    public Skill? Skill { get; set; }

    [Range(1, 200)]
    public int Hours { get; set; }

    [StringLength(500)]
    public string? Message { get; set; }

    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
}
--- End of file ---

--- File: Views/Projects/Details.cshtml ---
@model Project
@{
    ViewData["Title"] = Model.Title;
}

<nav aria-label="breadcrumb">
    <ol class="breadcrumb">
        <li class="breadcrumb-item"><a asp-action="Index">Projects</a></li>
        <li class="breadcrumb-item active" aria-current="page">@Model.Title</li>
    </ol>
</nav>

<div class="d-flex align-items-center gap-3 mb-2">
    <h1 class="mb-0">@Model.Title</h1>
    <partial name="_StatusBadge" model="Model.Status" />
</div>
<p class="text-muted">
    Posted by @(Model.Owner?.UserName ?? "unknown") on @Model.CreatedAt.ToLocalTime().ToString("d MMM yyyy")
    · Deadline @Model.Deadline.ToString("d MMM yyyy")
</p>

<div class="row g-4">
    <div class="col-lg-8">
        <h4>About the project</h4>
        <p>@Model.Description</p>

        <h4 class="mt-4">Pledges</h4>
        @if (!Model.Pledges.Any())
        {
            <p class="text-muted">No pledges yet.</p>
        }
        else
        {
            <table class="table align-middle">
                <thead>
                <tr>
                    <th>Student</th>
                    <th>Skill</th>
                    <th class="text-end">Hours</th>
                    <th>Message</th>
                </tr>
                </thead>
                <tbody>
                @foreach (var pledge in Model.Pledges.OrderByDescending(p => p.CreatedAt))
                {
                    <tr>
                        <td>@pledge.User?.UserName</td>
                        <td><span class="skill-chip">@pledge.Skill?.Name</span></td>
                        <td class="text-end">@pledge.Hours</td>
                        <td>@pledge.Message</td>
                    </tr>
                }
                </tbody>
            </table>
        }
    </div>

    <div class="col-lg-4">
        <div class="card shadow-sm">
            <div class="card-body">
                <h5 class="card-title">Skills needed</h5>
                @foreach (var skill in Model.SkillsNeeded.OrderBy(s => s.Name))
                {
                    <span class="skill-chip">@skill.Name</span>
                }
            </div>
        </div>
    </div>
</div>

<a asp-action="Index" class="btn btn-outline-secondary mt-4">← Back to projects</a>
--- End of file ---

User story: As a student, I want to offer one of my skills and a number of hours to a project,
so that the project owner gets the help they need.
Rules: only logged-in users; you cannot pledge to your own project; only Open projects accept
pledges; you can only offer a skill the project needs; hours between 1 and 200.

First give me a plan. Then write:
1. ViewModels/PledgeFormViewModel.cs,
2. a PledgesController with Create (GET and POST),
3. Views/Pledges/Create.cshtml with a drop-down of only the skills this project needs,
4. an "Offer your knowledge" button on the details page (and what to show instead
   when the user is not logged in or is the owner).
```

### 2.2 The "skills covered" progress bar

```text
In our app SkillPledge a project needs several skills. A skill is "covered" when at least
one pledge offers it. Here are the models and the controller:

--- File: Models/Project.cs ---
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Identity;

namespace SkillPledge.Models;

/// <summary>
/// A student project that asks the crowd for knowledge instead of money.
/// </summary>
public class Project
{
    public int Id { get; set; }

    [Required]
    [StringLength(120)]
    public string Title { get; set; } = string.Empty;

    [Required]
    [StringLength(2000)]
    public string Description { get; set; } = string.Empty;

    [DataType(DataType.Date)]
    public DateTime Deadline { get; set; }

    public ProjectStatus Status { get; set; } = ProjectStatus.Open;

    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;

    // The student who posted the project
    [Required]
    public string OwnerId { get; set; } = string.Empty;
    public IdentityUser? Owner { get; set; }

    // Skills the project is looking for (many-to-many, table ProjectSkills)
    public ICollection<Skill> SkillsNeeded { get; set; } = new List<Skill>();

    // Offers of knowledge from other students
    public ICollection<Pledge> Pledges { get; set; } = new List<Pledge>();
}

public enum ProjectStatus
{
    Open,
    InProgress,
    Completed
}
--- End of file ---

--- File: Models/Pledge.cs ---
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Identity;

namespace SkillPledge.Models;

/// <summary>
/// A pledge is our "currency": a student offers one skill and a number of hours to a project.
/// </summary>
public class Pledge
{
    public int Id { get; set; }

    public int ProjectId { get; set; }
    public Project? Project { get; set; }

    // The student who offers help
    [Required]
    public string UserId { get; set; } = string.Empty;
    public IdentityUser? User { get; set; }

    public int SkillId { get; set; }
    public Skill? Skill { get; set; }

    [Range(1, 200)]
    public int Hours { get; set; }

    [StringLength(500)]
    public string? Message { get; set; }

    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
}
--- End of file ---

--- File: Controllers/ProjectsController.cs ---
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using SkillPledge.Data;

namespace SkillPledge.Controllers;

/// <summary>
/// Sprint 1: the "R" in CRUD – list and view projects.
/// Create, Edit and Delete follow in Sprint 2.
/// </summary>
public class ProjectsController(ApplicationDbContext db) : Controller
{
    // GET: /Projects
    public async Task<IActionResult> Index()
    {
        var projects = await db.Projects
            .AsNoTracking()
            .Include(p => p.Owner)
            .Include(p => p.SkillsNeeded)
            .Include(p => p.Pledges)
            .OrderByDescending(p => p.CreatedAt)
            .ThenByDescending(p => p.Id)
            .ToListAsync();

        return View(projects);
    }

    // GET: /Projects/Details/5
    public async Task<IActionResult> Details(int? id)
    {
        if (id is null)
        {
            return NotFound();
        }

        var project = await db.Projects
            .AsNoTracking()
            .Include(p => p.Owner)
            .Include(p => p.SkillsNeeded)
            .Include(p => p.Pledges).ThenInclude(pl => pl.User)
            .Include(p => p.Pledges).ThenInclude(pl => pl.Skill)
            .FirstOrDefaultAsync(p => p.Id == id);

        if (project is null)
        {
            return NotFound();
        }

        return View(project);
    }
}
--- End of file ---

Write a Razor partial view Views/Shared/_SkillsProgress.cshtml that shows
"3 of 5 skills covered" and a Bootstrap 5 progress bar.
Then show how to use it on the projects list (Index) and on the details page (Details).
Do the Include() calls in the controller already load everything the numbers need? Explain.
```

### 2.3 Withdraw a pledge

```text
Here is our PledgesController (reference solution of Sprint 2) and the details page
of our ASP.NET Core MVC app SkillPledge:

--- File: Controllers/PledgesController.cs ---
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.EntityFrameworkCore;
using SkillPledge.Data;
using SkillPledge.Models;
using SkillPledge.ViewModels;

namespace SkillPledge.Controllers;

/// <summary>
/// Sprint 2: students back a project with their knowledge.
/// A pledge = one skill + a number of hours, offered to one project.
/// </summary>
[Authorize]
public class PledgesController(ApplicationDbContext db, UserManager<IdentityUser> userManager) : Controller
{
    // GET: /Pledges/Create?projectId=5
    public async Task<IActionResult> Create(int projectId)
    {
        var project = await LoadProjectAsync(projectId);
        if (project is null)
        {
            return NotFound();
        }

        var problem = CheckCanPledge(project);
        if (problem is not null)
        {
            TempData["Error"] = problem;
            return RedirectToAction("Details", "Projects", new { id = projectId });
        }

        var form = new PledgeFormViewModel
        {
            ProjectId = project.Id,
            ProjectTitle = project.Title,
            SkillOptions = SkillOptions(project, null)
        };
        return View(form);
    }

    // POST: /Pledges/Create
    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Create(PledgeFormViewModel form)
    {
        var project = await LoadProjectAsync(form.ProjectId);
        if (project is null)
        {
            return NotFound();
        }

        var problem = CheckCanPledge(project);
        if (problem is not null)
        {
            TempData["Error"] = problem;
            return RedirectToAction("Details", "Projects", new { id = project.Id });
        }

        if (form.SkillId is not null && project.SkillsNeeded.All(s => s.Id != form.SkillId))
        {
            ModelState.AddModelError(nameof(form.SkillId), "This project does not need that skill.");
        }

        if (!ModelState.IsValid)
        {
            form.ProjectTitle = project.Title;
            form.SkillOptions = SkillOptions(project, form.SkillId);
            return View(form);
        }

        db.Pledges.Add(new Pledge
        {
            ProjectId = project.Id,
            UserId = userManager.GetUserId(User)!,
            SkillId = form.SkillId!.Value,
            Hours = form.Hours,
            Message = string.IsNullOrWhiteSpace(form.Message) ? null : form.Message.Trim()
        });
        await db.SaveChangesAsync();

        TempData["Message"] = "Thank you! Your pledge was added.";
        return RedirectToAction("Details", "Projects", new { id = project.Id });
    }

    private Task<Project?> LoadProjectAsync(int id) =>
        db.Projects
            .Include(p => p.SkillsNeeded)
            .FirstOrDefaultAsync(p => p.Id == id);

    // Business rules: no pledges to your own project, and only to open projects
    private string? CheckCanPledge(Project project)
    {
        if (project.OwnerId == userManager.GetUserId(User))
        {
            return "You cannot pledge to your own project.";
        }

        if (project.Status != ProjectStatus.Open)
        {
            return "This project is not open for pledges.";
        }

        return null;
    }

    private static List<SelectListItem> SkillOptions(Project project, int? selectedId) =>
        project.SkillsNeeded
            .OrderBy(s => s.Name)
            .Select(s => new SelectListItem(s.Name, s.Id.ToString(), s.Id == selectedId))
            .ToList();
}
--- End of file ---

--- File: Views/Projects/Details.cshtml ---
@model Project
@{
    ViewData["Title"] = Model.Title;
}

<nav aria-label="breadcrumb">
    <ol class="breadcrumb">
        <li class="breadcrumb-item"><a asp-action="Index">Projects</a></li>
        <li class="breadcrumb-item active" aria-current="page">@Model.Title</li>
    </ol>
</nav>

<div class="d-flex align-items-center gap-3 mb-2">
    <h1 class="mb-0">@Model.Title</h1>
    <partial name="_StatusBadge" model="Model.Status" />
</div>
<p class="text-muted">
    Posted by @(Model.Owner?.UserName ?? "unknown") on @Model.CreatedAt.ToLocalTime().ToString("d MMM yyyy")
    · Deadline @Model.Deadline.ToString("d MMM yyyy")
</p>

<div class="row g-4">
    <div class="col-lg-8">
        <h4>About the project</h4>
        <p>@Model.Description</p>

        <h4 class="mt-4">Pledges</h4>
        @if (!Model.Pledges.Any())
        {
            <p class="text-muted">No pledges yet.</p>
        }
        else
        {
            <table class="table align-middle">
                <thead>
                <tr>
                    <th>Student</th>
                    <th>Skill</th>
                    <th class="text-end">Hours</th>
                    <th>Message</th>
                </tr>
                </thead>
                <tbody>
                @foreach (var pledge in Model.Pledges.OrderByDescending(p => p.CreatedAt))
                {
                    <tr>
                        <td>@pledge.User?.UserName</td>
                        <td><span class="skill-chip">@pledge.Skill?.Name</span></td>
                        <td class="text-end">@pledge.Hours</td>
                        <td>@pledge.Message</td>
                    </tr>
                }
                </tbody>
            </table>
        }
    </div>

    <div class="col-lg-4">
        <div class="card shadow-sm">
            <div class="card-body">
                <h5 class="card-title">Skills needed</h5>
                @foreach (var skill in Model.SkillsNeeded.OrderBy(s => s.Name))
                {
                    <span class="skill-chip">@skill.Name</span>
                }
            </div>
        </div>
    </div>
</div>

<a asp-action="Index" class="btn btn-outline-secondary mt-4">← Back to projects</a>
--- End of file ---

Add a Withdraw action so a student can remove their own pledge – and only their own.
Use POST with an anti-forgery token, not a link, and add a small "Withdraw" button
in the pledges table, only next to the current user's pledges.
Explain why a delete should not be a GET request.
```

---

## 3. Could-have features

### 3.1 Search and filter

```text
Here is the projects list action and view of our ASP.NET Core MVC app SkillPledge,
and the Skill model:

--- File: Controllers/ProjectsController.cs (only the Index action) ---
    // GET: /Projects
    public async Task<IActionResult> Index()
    {
        var projects = await db.Projects
            .AsNoTracking()
            .Include(p => p.Owner)
            .Include(p => p.SkillsNeeded)
            .Include(p => p.Pledges)
            .OrderByDescending(p => p.CreatedAt)
            .ThenByDescending(p => p.Id)
            .ToListAsync();

        return View(projects);
    }
--- End of file ---

--- File: Views/Projects/Index.cshtml ---
@model IEnumerable<Project>
@{
    ViewData["Title"] = "Projects";
}

<div class="d-flex justify-content-between align-items-end mb-4">
    <div>
        <h1 class="mb-1">Projects looking for skills</h1>
        <p class="text-muted mb-0">Back a project with your knowledge – not with money.</p>
    </div>
</div>

@if (!Model.Any())
{
    <div class="alert alert-info">No projects yet. Be the first to post one!</div>
}
else
{
    <div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4">
        @foreach (var project in Model)
        {
            <div class="col">
                <div class="card h-100 shadow-sm project-card">
                    <div class="card-body d-flex flex-column">
                        <div class="d-flex justify-content-between align-items-start mb-2">
                            <h5 class="card-title mb-0">@project.Title</h5>
                            <partial name="_StatusBadge" model="project.Status" />
                        </div>
                        <p class="card-text text-muted small mb-2">
                            by @(project.Owner?.UserName ?? "unknown") · deadline @project.Deadline.ToString("d MMM yyyy")
                        </p>
                        <p class="card-text">@project.Description</p>

                        <div class="mt-auto">
                            <p class="small fw-semibold mb-1">Skills needed</p>
                            <div class="mb-3">
                                @foreach (var skill in project.SkillsNeeded.OrderBy(s => s.Name))
                                {
                                    <span class="skill-chip">@skill.Name</span>
                                }
                            </div>
                            <div class="d-flex justify-content-between align-items-center">
                                <span class="small text-muted">@project.Pledges.Count pledge(s)</span>
                                <a asp-action="Details" asp-route-id="@project.Id" class="btn btn-sm btn-primary">View project</a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        }
    </div>
}
--- End of file ---

--- File: Models/Skill.cs ---
using System.ComponentModel.DataAnnotations;

namespace SkillPledge.Models;

/// <summary>
/// A skill that a project can need and a student can offer,
/// for example Marketing, UX design or Web development.
/// </summary>
public class Skill
{
    public int Id { get; set; }

    [Required]
    [StringLength(60)]
    public string Name { get; set; } = string.Empty;

    // Projects that need this skill (many-to-many, table ProjectSkills)
    public ICollection<Project> Projects { get; set; } = new List<Project>();
}
--- End of file ---

Add a search box (title or description) and a drop-down to filter projects by the skill they need.
Use a GET form so the filter appears in the URL. Keep the current filter values in the form
and add a "Clear" button. If our view already has more features than shown here, keep them.
```

### 3.2 Pick your own extra feature

```text
Our app SkillPledge (ASP.NET Core MVC, .NET 10, EF Core, Identity) connects students who
need skills with students who offer them. Models: Project (title, description, deadline,
status Open/InProgress/Completed, owner, skills needed), Skill, Pledge (user, skill, hours, message).
It already has: CRUD for projects, pledges, a skills-covered progress bar, search and filter.

Suggest 5 small extra features we could build in about 60 minutes as a team of 5–6 students
from different study fields (business, IT, design).
For each: what the user gets, which files change, and whether we need a database migration.
```

---

## 4. Debugging

### 4.1 Something does not work

```text
I am working on an ASP.NET Core MVC app called SkillPledge (.NET 10, EF Core, SQL Server,
ASP.NET Core Identity). In this sprint we added Create/Edit/Delete for projects
(ProjectsController + ProjectFormViewModel) and pledges (PledgesController + PledgeFormViewModel).
Something does not work.

Help me like a patient teacher:
1. First ask me what I did (which page, which button) and to paste the full error message
   and stack trace (from the error page or the Output window in Visual Studio).
2. Then ask me to paste only the one method or file you really need.
3. Explain the cause in plain words. Then suggest the smallest fix.
Ask one question at a time.
```

### 4.2 The form does not save

```text
When I submit the Create or Edit project form in our ASP.NET Core MVC app SkillPledge,
the page just reloads and nothing is saved. Here is the code (reference solution of Sprint 2 –
if ours is different, ask me to paste ours):

--- File: ViewModels/ProjectFormViewModel.cs ---
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding.Validation;
using Microsoft.AspNetCore.Mvc.Rendering;
using SkillPledge.Models;

namespace SkillPledge.ViewModels;

/// <summary>
/// The data of the Create and Edit project forms.
/// A view model only contains the fields the form may change – this protects
/// fields such as OwnerId or CreatedAt from being changed by a user (overposting).
/// </summary>
public class ProjectFormViewModel
{
    public int Id { get; set; }

    [Required]
    [StringLength(120)]
    [Display(Name = "Project title")]
    public string Title { get; set; } = string.Empty;

    [Required]
    [StringLength(2000)]
    [Display(Name = "Description")]
    public string Description { get; set; } = string.Empty;

    [Required]
    [DataType(DataType.Date)]
    [Display(Name = "Deadline")]
    public DateTime? Deadline { get; set; }

    [Display(Name = "Status")]
    public ProjectStatus Status { get; set; } = ProjectStatus.Open;

    [Display(Name = "Skills needed")]
    public List<int> SelectedSkillIds { get; set; } = new();

    // Filled by the controller to show the checkboxes – not sent by the form
    [ValidateNever]
    public List<SelectListItem> AvailableSkills { get; set; } = new();
}
--- End of file ---

--- File: Controllers/ProjectsController.cs (Create POST and ValidateForm) ---
    // POST: /Projects/Create
    [HttpPost]
    [Authorize]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Create(ProjectFormViewModel form)
    {
        ValidateForm(form, isNew: true);
        if (!ModelState.IsValid)
        {
            form.AvailableSkills = await SkillOptionsAsync(form.SelectedSkillIds);
            return View(form);
        }

        var skills = await db.Skills.Where(s => form.SelectedSkillIds.Contains(s.Id)).ToListAsync();

        var project = new Project
        {
            Title = form.Title.Trim(),
            Description = form.Description.Trim(),
            Deadline = form.Deadline!.Value.Date,
            Status = ProjectStatus.Open,
            OwnerId = userManager.GetUserId(User)!,
            SkillsNeeded = skills
        };

        db.Projects.Add(project);
        await db.SaveChangesAsync();

        TempData["Message"] = "Your project was posted.";
        return RedirectToAction(nameof(Details), new { id = project.Id });
    }

    // Rules that data annotations cannot express
    private void ValidateForm(ProjectFormViewModel form, bool isNew)
    {
        if (form.SelectedSkillIds.Count == 0)
        {
            ModelState.AddModelError(nameof(form.SelectedSkillIds), "Choose at least one skill your project needs.");
        }

        if (isNew && form.Deadline is not null && form.Deadline.Value.Date <= DateTime.Today)
        {
            ModelState.AddModelError(nameof(form.Deadline), "The deadline must be in the future.");
        }
    }
--- End of file ---

--- File: Views/Projects/_ProjectForm.cshtml ---
@model ProjectFormViewModel

<div asp-validation-summary="ModelOnly" class="alert alert-danger" role="alert"></div>

<div class="mb-3">
    <label asp-for="Title" class="form-label fw-semibold"></label>
    <input asp-for="Title" class="form-control" placeholder="e.g. Pixel Rangers – a 2D platformer game" />
    <span asp-validation-for="Title" class="text-danger"></span>
</div>

<div class="mb-3">
    <label asp-for="Description" class="form-label fw-semibold"></label>
    <textarea asp-for="Description" class="form-control" rows="5"
              placeholder="What are you building, and what help do you need?"></textarea>
    <span asp-validation-for="Description" class="text-danger"></span>
</div>

<div class="row">
    <div class="col-md-6 mb-3">
        <label asp-for="Deadline" class="form-label fw-semibold"></label>
        <input asp-for="Deadline" class="form-control" />
        <span asp-validation-for="Deadline" class="text-danger"></span>
    </div>

    @if (ViewData["ShowStatus"] is true)
    {
        <div class="col-md-6 mb-3">
            <label asp-for="Status" class="form-label fw-semibold"></label>
            <select asp-for="Status" asp-items="Html.GetEnumSelectList<ProjectStatus>()" class="form-select"></select>
        </div>
    }
</div>

<fieldset class="mb-4">
    <legend class="form-label fw-semibold fs-6">Skills needed</legend>
    <div class="row row-cols-2 row-cols-md-3 g-2">
        @foreach (var skill in Model.AvailableSkills)
        {
            <div class="col">
                <div class="form-check">
                    <input class="form-check-input" type="checkbox" name="SelectedSkillIds"
                           value="@skill.Value" id="skill-@skill.Value" checked="@skill.Selected" />
                    <label class="form-check-label" for="skill-@skill.Value">@skill.Text</label>
                </div>
            </div>
        }
    </div>
    <span asp-validation-for="SelectedSkillIds" class="text-danger"></span>
</fieldset>
--- End of file ---

Help me find out why ModelState is not valid. Show me how to see all validation
errors while debugging (a breakpoint and a short code snippet), and check the field names
in the form against the view model. Also explain why AvailableSkills has [ValidateNever].
```

### 4.3 Database error when saving or deleting

```text
I get an error from Entity Framework Core (for example DbUpdateException) when I save or
delete a project or a pledge in our ASP.NET Core MVC app SkillPledge. Here is our DbContext:

--- File: Data/ApplicationDbContext.cs ---
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;
using SkillPledge.Models;

namespace SkillPledge.Data;

public class ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) : IdentityDbContext(options)
{
    public DbSet<Project> Projects => Set<Project>();
    public DbSet<Skill> Skills => Set<Skill>();
    public DbSet<Pledge> Pledges => Set<Pledge>();

    protected override void OnModelCreating(ModelBuilder builder)
    {
        // Keep this call first: it configures the ASP.NET Core Identity tables
        base.OnModelCreating(builder);

        builder.Entity<Skill>()
            .HasIndex(s => s.Name)
            .IsUnique();

        builder.Entity<Project>(project =>
        {
            // Store the status as readable text (Open, InProgress, Completed)
            project.Property(p => p.Status)
                .HasConversion<string>()
                .HasMaxLength(20);

            // A user cannot be deleted while they still own projects
            project.HasOne(p => p.Owner)
                .WithMany()
                .HasForeignKey(p => p.OwnerId)
                .OnDelete(DeleteBehavior.Restrict);

            // Many-to-many: a project needs many skills, a skill appears in many projects
            project.HasMany(p => p.SkillsNeeded)
                .WithMany(s => s.Projects)
                .UsingEntity(join => join.ToTable("ProjectSkills"));
        });

        builder.Entity<Pledge>(pledge =>
        {
            // Deleting a project also deletes its pledges
            pledge.HasOne(p => p.Project)
                .WithMany(p => p.Pledges)
                .HasForeignKey(p => p.ProjectId)
                .OnDelete(DeleteBehavior.Cascade);

            pledge.HasOne(p => p.User)
                .WithMany()
                .HasForeignKey(p => p.UserId)
                .OnDelete(DeleteBehavior.Restrict);

            pledge.HasOne(p => p.Skill)
                .WithMany()
                .HasForeignKey(p => p.SkillId)
                .OnDelete(DeleteBehavior.Restrict);
        });
    }
}
--- End of file ---

1. Explain in simple words what Cascade and Restrict mean for our relationships:
   what happens to pledges when a project is deleted, and why a user or a skill
   cannot be deleted while it is used.
2. Then ask me to paste the full error message and tell me which action I ran.
3. Suggest the safest fix. Do not change the database design without explaining why.
```

---

## 5. Git – working in parallel

### 5.1 Sync before you start

```text
Five or six of us work on the same ASP.NET Core project on different branches
(GitHub, Visual Studio 2026 and GitHub Desktop).
Explain the safest routine before I start a new user story and before I open a pull request,
so that we get as few merge conflicts as possible. Show the git commands and where to click
in GitHub Desktop. Which files cause the most conflicts in an ASP.NET Core project
(for example migrations and _Layout.cshtml) and how do we avoid that?
```

### 5.2 Merge conflict

```text
I get a merge conflict after "git merge main" in our team project (ASP.NET Core MVC).
1. Explain in simple words what the markers <<<<<<<, ======= and >>>>>>> mean.
2. Show me how to resolve it in Visual Studio 2026 (merge editor) and in GitHub Desktop.
3. Explain what to do if the conflict is in a migration file or in ApplicationDbContextModelSnapshot.cs.
4. Then ask me to paste the conflicted part, explain what each side means and how to decide
   which version to keep. Do not decide for me – we will decide together with the other author.
```

### 5.3 Review before merging

```text
Review this controller of our ASP.NET Core MVC app SkillPledge like a senior developer
before we merge it into main:

--- File: Controllers/PledgesController.cs ---
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.EntityFrameworkCore;
using SkillPledge.Data;
using SkillPledge.Models;
using SkillPledge.ViewModels;

namespace SkillPledge.Controllers;

/// <summary>
/// Sprint 2: students back a project with their knowledge.
/// A pledge = one skill + a number of hours, offered to one project.
/// </summary>
[Authorize]
public class PledgesController(ApplicationDbContext db, UserManager<IdentityUser> userManager) : Controller
{
    // GET: /Pledges/Create?projectId=5
    public async Task<IActionResult> Create(int projectId)
    {
        var project = await LoadProjectAsync(projectId);
        if (project is null)
        {
            return NotFound();
        }

        var problem = CheckCanPledge(project);
        if (problem is not null)
        {
            TempData["Error"] = problem;
            return RedirectToAction("Details", "Projects", new { id = projectId });
        }

        var form = new PledgeFormViewModel
        {
            ProjectId = project.Id,
            ProjectTitle = project.Title,
            SkillOptions = SkillOptions(project, null)
        };
        return View(form);
    }

    // POST: /Pledges/Create
    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Create(PledgeFormViewModel form)
    {
        var project = await LoadProjectAsync(form.ProjectId);
        if (project is null)
        {
            return NotFound();
        }

        var problem = CheckCanPledge(project);
        if (problem is not null)
        {
            TempData["Error"] = problem;
            return RedirectToAction("Details", "Projects", new { id = project.Id });
        }

        if (form.SkillId is not null && project.SkillsNeeded.All(s => s.Id != form.SkillId))
        {
            ModelState.AddModelError(nameof(form.SkillId), "This project does not need that skill.");
        }

        if (!ModelState.IsValid)
        {
            form.ProjectTitle = project.Title;
            form.SkillOptions = SkillOptions(project, form.SkillId);
            return View(form);
        }

        db.Pledges.Add(new Pledge
        {
            ProjectId = project.Id,
            UserId = userManager.GetUserId(User)!,
            SkillId = form.SkillId!.Value,
            Hours = form.Hours,
            Message = string.IsNullOrWhiteSpace(form.Message) ? null : form.Message.Trim()
        });
        await db.SaveChangesAsync();

        TempData["Message"] = "Thank you! Your pledge was added.";
        return RedirectToAction("Details", "Projects", new { id = project.Id });
    }

    // POST: /Pledges/Withdraw/12 – a student removes their own pledge
    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Withdraw(int id)
    {
        var pledge = await db.Pledges.FindAsync(id);
        if (pledge is null)
        {
            return NotFound();
        }

        if (pledge.UserId != userManager.GetUserId(User))
        {
            return Forbid();
        }

        db.Pledges.Remove(pledge);
        await db.SaveChangesAsync();

        TempData["Message"] = "Your pledge was withdrawn.";
        return RedirectToAction("Details", "Projects", new { id = pledge.ProjectId });
    }

    private Task<Project?> LoadProjectAsync(int id) =>
        db.Projects
            .Include(p => p.SkillsNeeded)
            .FirstOrDefaultAsync(p => p.Id == id);

    // Business rules: no pledges to your own project, and only to open projects
    private string? CheckCanPledge(Project project)
    {
        if (project.OwnerId == userManager.GetUserId(User))
        {
            return "You cannot pledge to your own project.";
        }

        if (project.Status != ProjectStatus.Open)
        {
            return "This project is not open for pledges.";
        }

        return null;
    }

    private static List<SelectListItem> SkillOptions(Project project, int? selectedId) =>
        project.SkillsNeeded
            .OrderBy(s => s.Name)
            .Select(s => new SelectListItem(s.Name, s.Id.ToString(), s.Id == selectedId))
            .ToList();
}
--- End of file ---

Check for bugs, missing validation, missing owner checks, security risks and unclear names.
List the problems by importance. Do not rewrite the whole code.
```

---

*More prompts with [square brackets] for your own code are in **PROMPTS.md**. Add the prompts that helped your team to the table at the end of PROMPTS.md.*

*Remember: AI is your pair programmer, not your replacement. Understand before you commit.*
