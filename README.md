# Hot Chocolate v16 BatchResolver Bug

`[BatchResolver]` hangs when parent returns `Task<T>` and there are multiple parent items.

## Run

```bash
dotnet run Program.cs
```

Test 1 and 2 complete, Test 3 hangs (Ctrl+C to exit).

## Version

- Hot Chocolate: 16.1.3
- .NET: 10.0
