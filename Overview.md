# Overview

## A simple example

Consider that you are writing an HTTP endpoint where a user can submit a rating for a movie. The incoming data might look like this:

```csharp
using System;

namespace MovieService;

public class RateMovieDto
{
    public Guid MovieId { get; set; }
    public int Rating { get; set; }
    public string Comment { get; set; }
}
```

The `MovieId` identifies the target movie, the `Rating` is a value between 0 and 5 and `Comment` is an optional text that the user might add. You can now add a method to your DTO class that uses Light.Validation to validate it. Please be sure to add using statements for the `Light.Validation` and `Light.Validation.Checks` namespaces.

```csharp
using Light.Validation;
using Light.Validation.Checks;

namespace MovieService;

public class RateMovieDto
{
    public Guid MovieId { get; set; }
    public int Rating { get; set; }
    public string Comment { get; set; }
    
    public bool CheckForErrors([NotNullWhen(true)] Dictionary<string, object>? errors)
    {
        var context = new ValidationContext();
        
        // Perform simple checks that add the corresponding default
        // error message to the context if necessary
        context.Check(MovieId).IsNotEmpty();
        context.Check(Rating).IsIn(Range.FromInclusive(0).ToInclusive(5));
        
        // Light.Validation automatically normalizes strings (null -> empty string,
        // trim all other strings), which is why we reassign the value
        // to the property here. This behavior can be configured when creating the context.
        Comment = context.Check(Comment).IsShorterThan(100).Value;
        
        // Finally, check if any errors were found
        return context.TryGetErrors(out errors);
    }
}
```

The heart of Light.Validation is the `ValidationContext`. After instantiating it, you call its `Check` method passing in a value that you want to validate. This will give you a `Check<T>` instance that you in turn can use to call extension methods on it. `Check<T>` is a struct and thus will not put any pressure on the Garbage Collector. In this example, we use the extension methods `IsNotEmpty` for the ID, `IsIn` range for the rating, and `IsShorterThan` for the comment. If any of these checks find a violation, an error is added to the internal errors dictionary of the validation context. In the last line, we then check if there are any errors by using the `TryGetErrors` method of the context.

You can then simply call this method in e.g. an ASP.NET Core MVC controller at the beginning of your action:

```csharp
[ApiController]
[Route("/api/movies/rate")]
[Authorize]
public class RateMovieController : ControllerBase
{
    [HttpPost]
    public async Task<IActionResult> RateMovie(RateMovieDto dto)
    {
        if (dto.CheckForErrors(out var errors))
            return BadRequest(errors); // or incorporate validation problem
            
         // Adding a movie rating to the database is omitted for brevity's sake
    }
}
```

In a similar way, you can incorporate the validation mechanism in Minimal APIs:

```csharp
app.MapPost("/api/movies/rate", ([FromBody] RateMovieDto dto) =>
{
    if (dto.CheckForErrors(out var errors))
        return Results.BadRequest(errors);
        
    // Adding a movie rating to the database is omitted for brevity's sake
});
```

The resulting body of the bad request would then look like the following JSON document (in case that all checks found errors):

```json
{
    "movieId": "movieId must not be an empty GUID",
    "rating": "rating must be in range from 0 (inclusive) to 5 (inclusive)",
    "comment": "comment must be shorter than 100"
}
```

> This is a simple example to quickly get you going. In a more realistic scenario, you might want to register the `ValidationContext` with a DI container to configure it centrally, and instantiate it via a factory.

## Using Validator objects

If you are used to working with frameworks like [FluentValidation](https://fluentvalidation.net/), you might want to write validation logic into dedicated classes. In Light.Validation, this can be done in a similar way, too:

```csharp
public class RateMoveDtoValidator : Validator<RateMovieDto>
{
    protected override void PerformValidation(ValidationContext context, RateMoveDto dto)
    {
        context.Check(dto.MovieId).IsNotEmpty();
        context.Check(dto.Rating).IsIn(Range.FromInclusive(0).ToInclusive(5));
        context.Check(dto.Comment).IsShorterThan(100);
    }
}
```

As you can see when overriding the `PerformValidation` method, this method provides you with a `ValidationContext` instance which you use in the same way as in the previous example: you call `Check` and pass in the value that you want to validate and then call one (or more) extension methods that perform the actual checks.

You can then e.g. register the validator with your DI container and inject an instance of this validator in your MVC controller. We recommend that you register each validator as a singleton by default.

```csharp
[ApiController]
[Route("/api/movies/rate")]
[Authorize]
public class RateMovieController : ControllerBase
{
    public RateMovieController(RateMoveDtoValidator validator) =>
        Validator = validator;

    private RateMovieDtoValidator Validator { get; }    

    [HttpPost]
    public async Task<IActionResult> RateMovie(RateMovieDto dto)
    {
        if (Validator.CheckForErrors(dto, out var errors))
            return BadRequest(errors); // or incorporate validation problem
            
         // Adding a movie rating to the database is omitted for brevity's sake
    }
}
```