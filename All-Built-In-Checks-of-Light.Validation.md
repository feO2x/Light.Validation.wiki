# All Built-In Checks of Light.Validation

Light.Validation comes with the following checks - most of them should be self-explanatory. If you want to add more checks to the library, please create [a new issue](https://github.com/feO2x/Light.Validation/issues/new).

## Common Checks

- `IsNotNull`: checks if a reference or a `Nullable<T>` is not null
- `IsEqualTo`: checks if the validated value is equal to a comparative value. There are overloads that use a custom `IEqualityComparer<T>`.
- `IsNotEqualTo`: checks if the validated value is not equal to a comparative value. There are overloads that use a custom `IEqualityComparer<T>`.
- `IsNotEmpty` for GUIDs: checks that a `Guid` is not empty.

## Comparable Checks

All these checks work on instances that implement `IComparable<T>`, e.g. `int`, `double`, `char` etc.

- `IsGreaterThan`: checks that the validated value is greater than a comparative value.
- `IsGreaterThanOrEqualTo`: checks that the validated value is greater than or equal to a comparative value.
- `IsLessThan`: checks that the validated value is less than a comparative value.
- `IsLessThanOrEqualTo`: checks that the validated value is less than or equal to a comparative value.
- `IsIn`: checks if the validated value is in the specified `Range<T>`.
- `IsNotIn`: checks if the validated value is in not in the specified `Range<T>`.

## Numeric Checks

- `Round`: this is not actually a check, but a transformation. It will round a floating-point number to the specified number of fractional digits. The midpoint rounding mode can also be set, its default value is `MidpointRounding.AwayFromZero`. If the number is shorter than the specified number of fractional digits, then it will not be changed. If you want to keep the rounded value, you need to reassign it to the DTO property or parameter. The `Round` check is available for the `double`, `float`, and `decimal` data types.

## String Checks

By default, when you call `ValidationContext.Check` with a string value, the value will be normalized. The normalization transforms null to an empty string and trims all other strings if necessary. You can change this behavior via the `ValidationContextOptions` which can be passed to the constructor of the validation context. The normalized value is not automatically written back to the DTO, so you have to assign it manually in your validation methods.

- `Normalize`: this is not actually a check, but performs the aforementioned normalization of a string value. You can call this extension method when you turned off automatic string normalization via the `ValidationContextOptions`. If you want to keep the normalized string value, you need to reassign it to the DTO property or parameter.
- `IsNotNullOrWhiteSpace`: checks that a string is not null, not empty, and not contains only white space.
- `IsMatching`: checks if the string matches a regular expression.
- `IsEmail`: checks if a string contains an @ character (which is not the first or last character in the string). This is the default way to check an email address in ASP.NET Core, you will usually have to send a mail to the address to verify if it exists or not.
- `IsLongerThan`: checks if a string is longer than the specified comparative length.
- `IsShorterThan`: checks if a string is shorter than the specified comparative length.
- `HasLengthIn`: checks if a string has its length within the specified `Range<int>`.
- `ContainsOnlyDigits` checks if a string contains only digits
- `ContainsOnlyLettersAndDigits`: checks if a string contains only letters and digits (this check uses the `char.IsLetterOrDigit` method internally).

## Collection Checks

There currently is only one collection check - we will extend these in future versions of Light.Validation.

- `HasCount`: checks that a collection has exactly the specified number of items.
