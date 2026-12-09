# To-Do-List

REST API for tasks built with ASP.NET Core, EF Core and SQL Server, with ASP.NET Core Identity for user accounts.

**Live demo:** none. This is an API only, with no client.

### What works

- Full CRUD over tasks: list all, get one, add, update, delete, plus JSON Patch for partial updates.
- Count of tasks.
- User accounts through the ASP.NET Core Identity endpoints (`/register`, `/login`).
- Adding a task requires an authenticated user.
- EF Core migrations for the tasks table and the user tables.
- OpenAPI document in development.

### Stack

- C# on .NET 10
- ASP.NET Core Web API with controllers
- EF Core with SQL Server
- ASP.NET Core Identity
- JSON Patch through Newtonsoft

### Run it

Set the connection string in `appsettings.json`:

```
"ConnectionStrings": {
  "DefaultConnection": "Server=...;Database=ToDoList;..."
}
```

Then:

```bash
dotnet ef database update
dotnet run
```

### API

| Method | Path | Auth | What it does |
| --- | --- | --- | --- |
| GET | /api/tasks | no | List all tasks |
| GET | /api/tasks/get/{id} | no | One task |
| GET | /api/tasks/getalldata | no | Count tasks |
| POST | /api/tasks | yes | Add a task |
| POST | /api/tasks/new | no | Add a task by name |
| PUT | /api/tasks/update | no | Update a task |
| PATCH | /api/tasks/patch/{id} | no | Patch a task |
| DELETE | /api/tasks/delete/{id} | no | Delete a task |
