# Choosing Between EasyResult and EasyResult<T>

SkyWebFramework.Results provides generic and non-generic result types so callers can communicate operation outcomes without forcing every operation to return a data payload.

## Use EasyResult when no data is returned

Choose the non-generic type for commands such as deleting a record, updating a setting, or triggering an operation where the caller only needs the outcome.

```csharp
EasyResult result = EasyResult.Ok("Settings updated");

EasyResult failure = EasyResult.Fail(
    "UPDATE_FAILED",
    "The settings could not be updated.");
```

## Use EasyResult<T> when data is returned

Choose the generic type when the caller needs a strongly typed value from the operation.

```csharp
EasyResult<User> result =
    EasyResult<User>.Ok(user, "User retrieved successfully");

EasyResult<User> missing =
    EasyResult<User>.NotFound("User not found");
```

## Quick decision guide

| Scenario | Recommended type |
|---|---|
| Delete a record and report the outcome | `EasyResult` |
| Update a setting without returning a model | `EasyResult` |
| Retrieve a user, order, or employee | `EasyResult<T>` |
| Create a resource and return the created model | `EasyResult<T>` |

The key question is whether the operation needs to return a data payload. If it does, use `EasyResult<T>`; otherwise, use `EasyResult`.
