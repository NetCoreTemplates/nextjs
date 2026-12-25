---
name: servicestack-api
description: Create, change, protect, call or test ServiceStack C# APIs. Use for work on Request/Response DTOs in MyApp.ServiceModel, Services in MyApp.ServiceInterface, validation, auth and roles, signing in with curl, API integration tests, or when an API returns an unexpected result.
---

# ServiceStack APIs

`AGENTS.md` has the rules for this project. Follow it where it differs from this skill.

For querying or CRUD on a database table use the `autoquery` skill instead, which doesn't need an implementation.

Each API is a Request DTO. Its name is its route: `GetBooking` is called at `/api/GetBooking`.

## 1. Define the DTOs

Keep all DTOs for a feature in one file in `MyApp.ServiceModel/`:

```csharp
[Tag("Bookings")]
[ValidateIsAuthenticated]
public class GetBooking : IGet, IReturn<GetBookingResponse>
{
    [ValidateGreaterThan(0)]
    public int Id { get; set; }
}
public class GetBookingResponse
{
    public Booking? Result { get; set; }
    public ResponseStatus? ResponseStatus { get; set; }
}
```

- Specify the response with `IReturn<T>`, or `IReturnVoid` if there is none
- Specify the HTTP method with `IGet`, `IPost`, `IPut`, `IPatch` or `IDelete`. The default is POST
- Return one item in `T? Result`, many of the same type in `List<T> Results`, otherwise use descriptive property names
- Include `ResponseStatus? ResponseStatus` in Response DTOs, which is populated with any errors
- Shared types that aren't a Request or Response DTO go in the `MyApp.ServiceModel.Types` namespace

## 2. Validate and protect

Use attributes instead of checks in the implementation:

| Attribute | On | Requires |
|---|---|---|
| `[ValidateNotEmpty]`, `[ValidateGreaterThan(0)]`, [others](https://docs.servicestack.net/declarative-validation) | Property | A valid value |
| `[ValidateIsAuthenticated]` | Request DTO | Any signed in user |
| `[ValidateHasRole("Employee")]` | Request DTO | A user with the role |
| `[ValidateIsAdmin]` | Request DTO | An Admin user |
| `[ValidateApiKey]` | Request DTO | A valid API Key |

An API without an auth attribute is public.

## 3. Implement

Add a method to a `Service` in `MyApp.ServiceInterface/`. No registration is needed:

```csharp
public class BookingServices(ILogger<BookingServices> log) : Service
{
    public async Task<object> Get(GetBooking request)
    {
        return new GetBookingResponse {
            Result = await Db.SingleByIdAsync<Booking>(request.Id)
                ?? throw HttpError.NotFound("Booking does not exist")
        };
    }
}
```

- Name the method after the HTTP method, or `Any` to handle all of them
- Return `object` or `Task<object>`
- Use `Db` for OrmLite, `Request` for the current request and `await GetSessionAsync()` for the signed in user. Inject anything else in the primary constructor
- Throw `HttpError.NotFound()`, `HttpError.Forbidden()`, `HttpError.Conflict()` or `ArgumentException` for errors. Don't catch exceptions to populate `ResponseStatus`

## 4. Update generated DTOs

If the UI uses generated TypeScript or JavaScript DTOs, update them as described in `AGENTS.md`. Never edit them by hand.

## 5. Verify

Restart the App, then call the API. `AGENTS.md` lists the URL and the users created in development. This example uses the Bookings APIs, which not every project has:

```bash
B=https://localhost:5001; J=$(mktemp)
curl -ks -o /dev/null -w '%{http_code}\n' -c $J $B/api/Authenticate -H 'content-type: application/json' \
  -d '{"provider":"credentials","userName":"employee@email.com","password":"p@55wOrd"}'

curl -ks -b $J "$B/api/QueryBookings?Id=1"
curl -ks -b $J $B/api/CreateBooking -H 'content-type: application/json' \
  -d '{"name":"Test","roomType":"Queen","roomNumber":5,"cost":99,"bookingStartDate":"2030-01-01"}'
curl -ks -b $J -X PATCH $B/api/UpdateBooking -H 'content-type: application/json' -d '{"id":1,"cost":101}'
```

| Response | Meaning |
|---|---|
| 401, or 302 to a login page | Not signed in, use the cookies from `Authenticate` |
| 403 | Signed in without the required role |
| 400 | Invalid, see `responseStatus.errors` for each field |
| 404, or HTML instead of JSON | The API doesn't exist in the running App. Check its name and restart the App |

Unknown query string parameters and JSON properties are ignored, so check spelling when a value has no effect.

Then add a test to `MyApp.Tests`. If it has a `TestApp.cs`, use it to test the real App in-memory with a new database, following `BookingsTests.cs`:

```csharp
var client = await app.CreateApiClientAsync("employee@email.com");
var api = await client.ApiAsync(new GetBooking { Id = 1 });
Assert.That(api.Response?.Result?.Name, Is.EqualTo("First Booking!"));
```

Test that users without access are refused as well as the successful result.
