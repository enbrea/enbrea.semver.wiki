## Introduction

**Enbrea.SemVer** is a lightweight .NET implementation of [Semantic Versioning 2.0.0](https://semver.org) for parsing, validating, comparing, formatting, and working with semantic versions and version ranges.

* Supports `.NET 10`, `.NET 9`, and `.NET 8`
* Strict validation of supported SemVer 2.0.0 syntax
* Parse strings and character spans into strongly typed semantic version objects
* Full SemVer prerelease precedence support, including `alpha`, `alpha.1`, `beta.2`, and `rc.1`
* Support for build metadata such as `+build.123`, without affecting version precedence
* Correct comparison of arbitrarily large numeric prerelease identifiers without numeric overflow
* Implements `IComparable<T>`, `IEquatable<T>`, `IParsable<T>`, and `ISpanParsable<T>`
* Parse and evaluate semantic version ranges with inclusive, exclusive, and unbounded endpoints
* Zero external dependencies

## Installation

Install the package from [NuGet](https://www.nuget.org/packages/Enbrea.SemVer) using the .NET CLI:

``` bash
dotnet add package Enbrea.SemVer
```

Or using the Package Manager Console in Visual Studio:

``` powershell
Install-Package Enbrea.SemVer
```

Or add the package reference directly to your project file:

``` xml
<ItemGroup>
  <PackageReference Include="Enbrea.SemVer" Version="x.y.z" />
</ItemGroup>
```

Replace `x.y.z` with the desired package version.

## Getting started

Create a semantic version by parsing its string representation:

```csharp
using Enbrea.SemVer;

var version = SemanticVersion.Parse("1.2.3-beta.1+build.42");

Console.WriteLine(version.Major);         // 1
Console.WriteLine(version.Minor);         // 2
Console.WriteLine(version.Patch);         // 3
Console.WriteLine(version.PreRelease);    // beta.1
Console.WriteLine(version.BuildMetadata); // build.42
Console.WriteLine(version.IsPrerelease);  // True
Console.WriteLine(version.HasBuildMetadata); // True
```

Use `TryParse` when invalid input should not throw an exception:

```csharp
if (SemanticVersion.TryParse("2.0.0", out var version))
{
    Console.WriteLine(version);
}
```

Semantic versions can be compared using the standard comparison operators:

```csharp
var prerelease = SemanticVersion.Parse("2.0.0-rc.1");
var stable = SemanticVersion.Parse("2.0.0");

Console.WriteLine(prerelease < stable); // True
```

Build metadata does not affect SemVer precedence, but it is considered when testing versions for equality:

```csharp
var first = SemanticVersion.Parse("1.0.0+build.1");
var second = SemanticVersion.Parse("1.0.0+build.2");

Console.WriteLine(first.HasSamePrecedence(second)); // True
Console.WriteLine(first == second);                 // False
```

Version ranges can be parsed and used to test whether a version falls within a supported range:

```csharp
var range = SemanticVersionRange.Parse("[1.0.0,2.0.0)");

Console.WriteLine(range.Satisfies(SemanticVersion.Parse("1.5.0"))); // True
Console.WriteLine(range.Satisfies(SemanticVersion.Parse("2.0.0"))); // False
```

## Working with semantic versions

The [SemanticVersion](../blob/main/src/SemanticVersion.cs) class represents a semantic version according to the [Semantic Versioning 2.0.0](https://semver.org) specification. It provides functionality for parsing, validating, comparing, and creating modified versions.

For more information, see:

+ [The SemanticVersion class](The-SemanticVersion-Class)

## Working with version ranges

The [SemanticVersionRange](../blob/main/src/SemanticVersionRange.cs) class represents a range of semantic versions defined by optional lower and upper bounds. Each bound can be inclusive, exclusive, or omitted.

Version ranges use interval notation:

Range           | Meaning                                                                          
--------------- | -------
`1.2.3`         | Equivalent to `[1.2.3,)`; specifies version `1.2.3` or later with no upper bound 
`[1.2.3]`       | Specifies an exact-precedence range for `1.2.3`                                  
`[1.0.0,2.0.0)` | Includes `1.0.0` and excludes `2.0.0`                                            
`(,2.0.0]`      | Specifies no lower bound and includes `2.0.0`                                    

Square brackets (`[` and `]`) indicate inclusive bounds, while parentheses (`(` and `)`) indicate exclusive or unbounded bounds.

For more information, see:

+ [The SemanticVersionRange class](The-SemanticVersionRange-Class)
