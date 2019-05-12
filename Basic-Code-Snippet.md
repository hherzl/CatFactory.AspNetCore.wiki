```csharp
// Import database
var database = SqlServerDatabaseFactory
    .Import("server=(local);database=OnlineStore;integrated security=yes;", "dbo.sysdiagrams");

// Create instance of Entity Framework Core Project
var entityFrameworkProject = new EntityFrameworkCoreProject
{
    Name = "OnlineStore.Core",
    Database = database,
    OutputDirectory = "C:\\Projects\\OnlineStore.Core"
};

// Apply settings for project
entityFrameworkProject.GlobalSelection(settings =>
{
    settings.ForceOverwrite = true;
    settings.ConcurrencyToken = "Timestamp";
    settings.AuditEntity = new AuditEntity
    {
        CreationUserColumnName = "CreationUser",
        CreationDateTimeColumnName = "CreationDateTime",
        LastUpdateUserColumnName = "LastUpdateUser",
        LastUpdateDateTimeColumnName = "LastUpdateDateTime"
    };
});

entityFrameworkProject.Selection("Sales.OrderHeader", settings => settings.EntitiesWithDataContracts = true);

// Build features for project, group all entities by schema into a feature
entityFrameworkProject.BuildFeatures();

// Scaffolding =^^=
entityFrameworkProject
    .ScaffoldEntityLayer()
    .ScaffoldDataLayer();

var aspNetCoreProject = entityFrameworkProject
    .CreateAspNetCoreProject("OnlineStore.WebAPI", "C:\\Projects\\OnlineStore.WebAPI");

aspNetCoreProject.GlobalSelection(settings => settings.ForceOverwrite = true);

aspNetCoreProject.ScaffoldAspNetCore();
```

:warning: This code snippet works with [`Online Store database`](https://github.com/hherzl/EntityFrameworkCore2ForTheEnterprise/tree/master/Resources/Database)
