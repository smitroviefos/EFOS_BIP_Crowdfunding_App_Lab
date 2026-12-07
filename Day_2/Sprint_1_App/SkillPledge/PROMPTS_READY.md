# PROMPTS_READY.md – Sprint 1

**Ready-to-use prompts** for **Coding Sprint 1** of SkillPledge. Every prompt already contains the code it needs – **copy the whole block and paste it**, nothing to fill in.

Use them with **Claude, ChatGPT or Gemini** in the browser or with **GitHub Copilot Chat** in your IDE.

> **How to use these prompts**
> 1. Click the copy button of a block, paste it into the AI chat, press Enter. Start a **new chat** for each prompt.
> 2. The code inside the prompts is the **Sprint 1 starter project** (`Day_2/Sprint_1_App`). If your team has already changed a file a lot, use **PROMPTS.md** instead and paste your own version.
> 3. The debugging prompts make the AI ask you questions. The only thing you may need to paste then is the **error message** – the AI will tell you when.
> 4. **Never paste passwords** or real connection strings – write `[PASSWORD]` instead.
> 5. Read the answer before you paste any code. If you cannot explain it, ask the AI to explain it.

---

## 1. Understand the project

### 1.1 How does the app start?

```text
I am a student in an international team. We are building an ASP.NET Core MVC app called
SkillPledge (.NET 10, C#, Entity Framework Core, SQL Server, ASP.NET Core Identity).
It is a crowdfunding app where students back projects with knowledge instead of money.

Here is our Program.cs and appsettings.json:

--- File: Program.cs ---
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;
using SkillPledge.Data;

var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
// The connection string comes from appsettings.json (LocalDB on Windows).
// On a Mac with SQL Server in Docker, override it with user secrets – see README.md.
var connectionString = builder.Configuration.GetConnectionString("DefaultConnection") ??
                       throw new InvalidOperationException("Connection string 'DefaultConnection' not found.");
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(connectionString));
builder.Services.AddDatabaseDeveloperPageExceptionFilter();

// No e-mail confirmation in the workshop, so students can log in right after registering
builder.Services.AddDefaultIdentity<IdentityUser>(options => options.SignIn.RequireConfirmedAccount = false)
    .AddEntityFrameworkStores<ApplicationDbContext>();
builder.Services.AddControllersWithViews();

var app = builder.Build();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.UseMigrationsEndPoint();

    // Creates the database and adds demo data on the first run
    await DbSeeder.SeedAsync(app.Services);
}
else
{
    app.UseExceptionHandler("/Home/Error");
    // The default HSTS value is 30 days. You may want to change this for production scenarios, see https://aka.ms/aspnetcore-hsts.
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseRouting();

app.UseAuthorization();

app.MapStaticAssets();

app.MapControllerRoute(
        name: "default",
        pattern: "{controller=Home}/{action=Index}/{id?}")
    .WithStaticAssets();

app.MapRazorPages()
    .WithStaticAssets();

app.Run();
--- End of file ---

--- File: appsettings.json ---
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=SkillPledgeDb;Trusted_Connection=True;MultipleActiveResultSets=true"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
--- End of file ---

Explain in simple words what happens when the app starts, step by step.
Then list the 3 files I should read first to understand the project.
```

### 1.2 What is in the data model?

```text
Here are the model classes of our crowdfunding app SkillPledge, where students back
projects with knowledge instead of money (ASP.NET Core MVC, .NET 10, EF Core, SQL Server):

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

Here is our ApplicationDbContext:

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

1. Explain the relationships between the classes as if to a non-programmer.
2. Draw them as a simple text diagram.
3. Explain why OnDelete is set to Restrict for some relationships and Cascade for others.
```

### 1.3 Explain the projects controller line by line

```text
Our team has students from business, IT and design, and we are new to ASP.NET Core.
Explain this controller of our app SkillPledge line by line in simple English,
so that every one of us can follow. Mark the lines we are most likely to change in the next sprint.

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
```

---

## 2. Set up and connect the database

### 2.1 The app cannot connect to SQL Server

```text
Our ASP.NET Core MVC app SkillPledge (.NET 10, EF Core, SQL Server) does not start
because it cannot connect to the database. Here is how the connection is configured:

--- File: appsettings.json ---
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=SkillPledgeDb;Trusted_Connection=True;MultipleActiveResultSets=true"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
--- End of file ---

--- File: Program.cs ---
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;
using SkillPledge.Data;

var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
// The connection string comes from appsettings.json (LocalDB on Windows).
// On a Mac with SQL Server in Docker, override it with user secrets – see README.md.
var connectionString = builder.Configuration.GetConnectionString("DefaultConnection") ??
                       throw new InvalidOperationException("Connection string 'DefaultConnection' not found.");
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(connectionString));
builder.Services.AddDatabaseDeveloperPageExceptionFilter();

// No e-mail confirmation in the workshop, so students can log in right after registering
builder.Services.AddDefaultIdentity<IdentityUser>(options => options.SignIn.RequireConfirmedAccount = false)
    .AddEntityFrameworkStores<ApplicationDbContext>();
builder.Services.AddControllersWithViews();

var app = builder.Build();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.UseMigrationsEndPoint();

    // Creates the database and adds demo data on the first run
    await DbSeeder.SeedAsync(app.Services);
}
else
{
    app.UseExceptionHandler("/Home/Error");
    // The default HSTS value is 30 days. You may want to change this for production scenarios, see https://aka.ms/aspnetcore-hsts.
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseRouting();

app.UseAuthorization();

app.MapStaticAssets();

app.MapControllerRoute(
        name: "default",
        pattern: "{controller=Home}/{action=Index}/{id?}")
    .WithStaticAssets();

app.MapRazorPages()
    .WithStaticAssets();

app.Run();
--- End of file ---

On the Windows lab computers we use SQL Server LocalDB (the connection string above).
On a Mac we use SQL Server in Docker, with the connection string in .NET user secrets.

Help me find the problem step by step. First ask me which computer I use
(Windows with LocalDB or Mac with Docker) and to paste the full error message.
Then ask me to check one thing at a time. Explain the most likely cause in plain words,
then give the smallest fix and tell me how to check that it worked.
Never ask me for my password.
```

### 2.2 LocalDB or Docker?

```text
Our team uses Windows lab computers with Visual Studio 2026 and some of us have Macs.
Explain the difference between SQL Server LocalDB and SQL Server in Docker
for a student project. Which connection string format does each one use?
Keep it short and give one example for each (with [PASSWORD] instead of a real password).
Our database is called SkillPledgeDb.
```

### 2.3 Keep the password out of GitHub

```text
I work on a Mac with SQL Server in Docker. Our ASP.NET Core project SkillPledge uses this
appsettings.json for the Windows lab computers (LocalDB):

--- File: appsettings.json ---
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=SkillPledgeDb;Trusted_Connection=True;MultipleActiveResultSets=true"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
--- End of file ---

Explain step by step how to use .NET user secrets so that my Docker connection string
(key ConnectionStrings:DefaultConnection, database SkillPledgeDb, user sa, password [PASSWORD])
is used only on my computer and never goes to GitHub.
Show the commands for zsh on macOS, run from the folder that contains SkillPledge.csproj.
Remind me to use single quotes around the connection string in zsh.
```

---

## 3. Migrations and demo data

### 3.1 What is a migration?

```text
Our ASP.NET Core app SkillPledge (.NET 10, EF Core, SQL Server) has these model classes
and this DbContext:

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

The project already has two migrations in Data/Migrations: CreateIdentitySchema and AddSkillPledgeDomain.

1. Explain what a migration is in two sentences.
2. List the tables that exist in the database because of these classes (including ProjectSkills).
3. Give me the exact commands to create a new migration called [MigrationName] in the folder
   Data/Migrations and apply it – once for the Package Manager Console in Visual Studio
   and once for the dotnet CLI (terminal / Rider).
4. Tell me how to check in Visual Studio (SQL Server Object Explorer) that a table was created.
```

### 3.2 A migration error

```text
I get an error when I create or apply a migration in our ASP.NET Core app SkillPledge
(.NET 10, EF Core, SQL Server). Here is our ApplicationDbContext:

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

First ask me which command I ran (Add-Migration / Update-Database / dotnet ef ...) and to paste
the full error message. Then explain the cause in plain words and give the smallest fix.
Do not change unrelated code.
```

### 3.3 Understand or extend the demo data

```text
Here is the DbSeeder of our ASP.NET Core app SkillPledge. It fills the database with demo data
on the first run. The model classes are below it.

--- File: Data/DbSeeder.cs ---
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;
using SkillPledge.Models;

namespace SkillPledge.Data;

/// <summary>
/// Creates the database (applies migrations) and fills it with demo data
/// the first time the app runs in Development.
/// </summary>
public static class DbSeeder
{
    // Demo accounts for the workshop only – never use such passwords in a real app
    public const string DemoPassword = "Demo!2026";

    private static readonly string[] SkillNames =
    [
        "Marketing", "Business plan", "Graphic design", "UX design",
        "Web development", "Mobile development", "Data analysis", "Financial planning",
        "Legal advice", "Social media", "Photography & video", "Copywriting"
    ];

    public static async Task SeedAsync(IServiceProvider services)
    {
        using var scope = services.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
        var userManager = scope.ServiceProvider.GetRequiredService<UserManager<IdentityUser>>();

        // Creates the database and all tables if they do not exist yet
        await db.Database.MigrateAsync();

        if (!await db.Skills.AnyAsync())
        {
            db.Skills.AddRange(SkillNames.Select(name => new Skill { Name = name }));
            await db.SaveChangesAsync();
        }

        if (await db.Projects.AnyAsync())
        {
            return; // demo data already exists
        }

        var ana = await EnsureUserAsync(userManager, "ana.demo@skillpledge.test");
        var luka = await EnsureUserAsync(userManager, "luka.demo@skillpledge.test");
        var skills = await db.Skills.ToDictionaryAsync(s => s.Name);

        var game = new Project
        {
            Title = "Pixel Rangers – a 2D platformer game",
            Description = "I am a computer science student building a 2D platformer for PC and mobile. " +
                          "The game works, but I know nothing about promotion, pricing or a business plan.",
            Deadline = DateTime.Today.AddDays(30),
            OwnerId = ana.Id,
            SkillsNeeded = { skills["Marketing"], skills["Business plan"], skills["Graphic design"] }
        };

        var cafe = new Project
        {
            Title = "Zero-waste campus café",
            Description = "Economics students planning a zero-waste café on campus. " +
                          "We have the business plan – we need a website, a booking flow and good photos.",
            Deadline = DateTime.Today.AddDays(45),
            OwnerId = luka.Id,
            SkillsNeeded = { skills["Web development"], skills["UX design"], skills["Photography & video"] }
        };

        var languageApp = new Project
        {
            Title = "Language exchange app for Erasmus students",
            Description = "A mobile app that matches Erasmus students who want to practise each other's languages.",
            Deadline = DateTime.Today.AddDays(60),
            OwnerId = ana.Id,
            SkillsNeeded = { skills["Mobile development"], skills["Legal advice"], skills["Social media"] }
        };

        var farmersMarket = new Project
        {
            Title = "Online market for local farmers",
            Description = "Helping small farmers from Slavonia sell their products online. " +
                          "We need a web shop prototype, a pricing model and a social media campaign.",
            Deadline = DateTime.Today.AddDays(20),
            Status = ProjectStatus.InProgress,
            OwnerId = luka.Id,
            SkillsNeeded = { skills["Web development"], skills["Financial planning"], skills["Social media"] }
        };

        db.Projects.AddRange(game, cafe, languageApp, farmersMarket);
        await db.SaveChangesAsync();

        db.Pledges.AddRange(
            new Pledge
            {
                ProjectId = game.Id, UserId = luka.Id, SkillId = skills["Marketing"].Id, Hours = 10,
                Message = "I can prepare a launch campaign and a simple marketing plan."
            },
            new Pledge
            {
                ProjectId = farmersMarket.Id, UserId = ana.Id, SkillId = skills["Web development"].Id, Hours = 15,
                Message = "I can build the first version of the web shop."
            });
        await db.SaveChangesAsync();
    }

    private static async Task<IdentityUser> EnsureUserAsync(UserManager<IdentityUser> userManager, string email)
    {
        var user = await userManager.FindByEmailAsync(email);
        if (user is not null)
        {
            return user;
        }

        user = new IdentityUser { UserName = email, Email = email, EmailConfirmed = true };
        var result = await userManager.CreateAsync(user, DemoPassword);
        if (!result.Succeeded)
        {
            throw new InvalidOperationException(
                "Could not create demo user: " + string.Join("; ", result.Errors.Select(e => e.Description)));
        }

        return user;
    }
}
--- End of file ---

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

1. Explain when this code runs and why it does not add the data twice.
2. Add 2 more realistic demo projects from different study fields
   (for example tourism and music), each needing 2–3 of the existing skills.
   Use the same style as the existing code.
3. Tell me what I must do so that the new projects appear, because the seeder
   stops when projects already exist.
```

---

## 4. Build the first pages

### 4.1 Improve the projects list

```text
Context: ASP.NET Core MVC (.NET 10), Razor views, Bootstrap 5 (already in the project).
This is our app SkillPledge, where students back projects with knowledge instead of money.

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

--- File: Views/Shared/_StatusBadge.cshtml ---
@model ProjectStatus
@{
    var (label, css) = Model switch
    {
        ProjectStatus.Open => ("Open", "text-bg-success"),
        ProjectStatus.InProgress => ("In progress", "text-bg-warning"),
        ProjectStatus.Completed => ("Completed", "text-bg-secondary"),
        _ => (Model.ToString(), "text-bg-light")
    };
}
<span class="badge @css">@label</span>
--- End of file ---

Change Views/Projects/Index.cshtml like this:
1. show only the first 150 characters of the description, followed by "…" if it is longer,
2. show "X days left" next to the deadline,
3. give the card a warning border when the deadline is in 7 days or less.
Keep using Bootstrap classes, keep the code simple and explain each part.
Show the complete new file.
```

### 4.2 Show more information on the details page

```text
Here is the Details view, the model classes and the controller of our ASP.NET Core MVC app SkillPledge:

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

Add to the details page:
1. the total number of hours pledged,
2. a list of the needed skills that nobody has offered yet ("Still missing").
First tell me your plan in 3 steps, then show only the code that changes.
```

### 4.3 Add a "How it works" page to the menu

```text
Here is the HomeController and the _Layout.cshtml of our ASP.NET Core MVC app SkillPledge:

--- File: Controllers/HomeController.cs ---
using System.Diagnostics;
using Microsoft.AspNetCore.Mvc;
using SkillPledge.Models;

namespace SkillPledge.Controllers;

public class HomeController : Controller
{
    public IActionResult Index()
    {
        return View();
    }

    public IActionResult Privacy()
    {
        return View();
    }

    [ResponseCache(Duration = 0, Location = ResponseCacheLocation.None, NoStore = true)]
    public IActionResult Error()
    {
        return View(new ErrorViewModel { RequestId = Activity.Current?.Id ?? HttpContext.TraceIdentifier });
    }
}
--- End of file ---

--- File: Views/Shared/_Layout.cshtml ---
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8"/>
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
    <title>@ViewData["Title"] - SkillPledge</title>
    <script type="importmap"></script>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.min.css"/>
    <link rel="stylesheet" href="~/css/site.css" asp-append-version="true"/>
    <link rel="stylesheet" href="~/SkillPledge.styles.css" asp-append-version="true"/>
</head>
<body>
<header>
    <nav class="navbar navbar-expand-sm navbar-toggleable-sm navbar-light bg-white border-bottom box-shadow mb-3">
        <div class="container-fluid">
            <a class="navbar-brand" asp-area="" asp-controller="Home" asp-action="Index">SkillPledge</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target=".navbar-collapse" aria-controls="navbarSupportedContent"
                    aria-expanded="false" aria-label="Toggle navigation">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="navbar-collapse collapse d-sm-inline-flex justify-content-between">
                <ul class="navbar-nav flex-grow-1">
                    <li class="nav-item">
                        <a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="Index">Home</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link text-dark" asp-area="" asp-controller="Projects" asp-action="Index">Projects</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="Privacy">Privacy</a>
                    </li>
                </ul>
                <partial name="_LoginPartial"/>
            </div>
        </div>
    </nav>
</header>
<div class="container">
    <main role="main" class="pb-3">
        @RenderBody()
    </main>
</div>

<footer class="border-top footer text-muted">
    <div class="container">
        &copy; 2026 - SkillPledge · BIP Crowdfunding Business Application Lab, EFOS Osijek - <a asp-area="" asp-controller="Home" asp-action="Privacy">Privacy</a>
    </div>
</footer>
<script src="~/lib/jquery/dist/jquery.min.js"></script>
<script src="~/lib/bootstrap/dist/js/bootstrap.bundle.min.js"></script>
<script src="~/js/site.js" asp-append-version="true"></script>
@await RenderSectionAsync("Scripts", required: false)
</body>
</html>
--- End of file ---

Add a page "How it works" that explains SkillPledge in 3 steps
(post a project with the skills you need → students offer skills and hours → work together).
1. Add a HowItWorks action to HomeController.
2. Create Views/Home/HowItWorks.cshtml with Bootstrap 5 cards.
3. Add a menu link using tag helpers (asp-controller, asp-action).
Show only the lines I need to add and where to add them.
```

---

## 5. Debugging

### 5.1 Something does not work

```text
I am working on an ASP.NET Core MVC app called SkillPledge (.NET 10, EF Core, SQL Server,
ASP.NET Core Identity, Razor views, Bootstrap 5). It has Projects, Skills and Pledges.
Something does not work.

Help me like a patient teacher:
1. First ask me what I did (which page, which button) and to paste the full error message
   and stack trace (from the error page or the Output window in Visual Studio).
2. Then ask me to paste only the one method or file you really need.
3. Explain the cause in plain words. Then suggest the smallest fix.
Ask one question at a time.
```

### 5.2 Data does not appear on the page

```text
My page /Projects in our ASP.NET Core MVC app SkillPledge shows no projects,
but the table Projects in the database has rows. Here is the controller and the view:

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

Help me find the problem step by step. Ask me to check one thing at a time
(connection string, database name, migrations, the query, the view).
```

---

## 6. Git and teamwork

### 6.1 My first pull request

```text
Explain step by step how I make my first pull request on GitHub for our team project:
create a branch called feature/add-my-name, add my name to README.md, commit, push
and open the pull request.
Show the commands for the terminal, and also where to click in Visual Studio 2026
and in GitHub Desktop.
```

### 6.2 Merge conflict

```text
I get a merge conflict after "git merge main" in our team project (ASP.NET Core MVC).
1. Explain in simple words what a merge conflict is and what the markers
   <<<<<<<, ======= and >>>>>>> mean.
2. Show me how to resolve it in Visual Studio 2026 (merge editor) and in GitHub Desktop.
3. Then ask me to paste the conflicted part, explain what each side means and how
   to decide which version to keep. Do not decide for me – our team will decide together.
```

### 6.3 Review our code

```text
Review this controller of our ASP.NET Core MVC app SkillPledge like a senior developer
before we merge it into main:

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

Check for bugs, missing validation, unclear names, performance problems
and anything that only works on one computer.
List the problems by importance. Do not rewrite the whole code.
```

---

*More prompts with [square brackets] for your own code are in **PROMPTS.md**. Add the prompts that helped your team to the table at the end of PROMPTS.md.*

*Remember: AI is your pair programmer, not your replacement. Understand before you commit.*
