# MCMS


## Datatables Serverside Search
### Simple One To Many
```cs
[TableColumn(DbColumn = "User.FirstName", DbFuncFormat = "MDbFunctions.Concat({0}, ' ', x.User.LastName)")]
public string UserDisplay => User?.ToString() ?? Id;
```


### Simple Many To Many
```cs

public List<ParticipantViewModel> Participants { get; set; }

[TableColumn(DbColumn = "Participants",
        DbFuncFormat = "{0}.Any(p=> <condition>)<sel>MDbFunctions.Concat(p.User.FirstName, ' ', p.User.LastName)",
        Orderable = ServerClient.None)]

[DisplayName("Participants")]
public string ProjectsNames => string.Join(", ", Participants.Select(p => p.FullName);
```
