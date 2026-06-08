## Introduction

A lightweight .NET implementation of Semantic Versioning ([SemVer](https://semver.org)) for parsing, comparing, and formatting version numbers.

+ Supports `.NET 10`, `.NET 9` and `.NET 8`
+ Parse version strings into strongly typed objects
+ Compare versions using standard comparison operators
+ Full SemVer pre-release precedence support (alpha, alpha.1, beta.2, rc.1, etc.)
+ Support for build metadata (+build.123)
+ Convert versions to and from string representations
+ Implements `IComparable<T>` and `IEquatable<T>`
+ Zero dependencies

## Installation

Add the package reference to your .NET project:

```bash
dotnet add package Enbrea.SemVer
```

## Creating Versions

Create a version directly using the constructor:

```csharp
using Enbrea.SemVer;

var version = new SemanticVersion(1, 2, 3);
```

With a pre-release label:

```csharp
var version = new SemanticVersion(1, 2, 3, "beta");
```

With pre-release information and build metadata:

```csharp
var version = new SemanticVersion(1, 2, 3, "rc.1", "build.42");
```

## Parsing Version Strings

Use `SemanticVersion.From()` to parse version strings.

### Release Version

```csharp
var version = SemanticVersion.From("1.2.3");
```

### Pre-release Version

```csharp
var version = SemanticVersion.From("1.2.3-beta");
```

### Build Metadata

```csharp
var version = SemanticVersion.From("1.2.3+build.42");
```

### Pre-release with Build Metadata

```csharp
var version = SemanticVersion.From("1.2.3-rc.1+build.42");
```

## Version Components

A semantic version consists of the following components:

| Property | Description |
|-----------|-------------|
| `Major` | Major version number |
| `Minor` | Minor version number |
| `Patch` | Patch version number |
| `PreRelease` | Optional pre-release label |
| `BuildMetadata` | Optional build metadata |

Example:

```csharp
var version = SemanticVersion.From("1.2.3-alpha.1+build.42");

Console.WriteLine(version.Major);         // 1
Console.WriteLine(version.Minor);         // 2
Console.WriteLine(version.Patch);         // 3
Console.WriteLine(version.PreRelease);    // alpha.1
Console.WriteLine(version.BuildMetadata); // build.42
```

## String Formatting

Convert a version back to its string representation using `ToString()`.

```csharp
var version = new SemanticVersion(1, 2, 3, "rc.1", "build.42");

Console.WriteLine(version);
// 1.2.3-rc.1+build.42
```

## Version Comparison

`SemanticVersion` implements `IComparable<SemanticVersion>` and supports all standard comparison operators.

### Equality

```csharp
var v1 = SemanticVersion.From("1.2.3");
var v2 = SemanticVersion.From("1.2.3");

Console.WriteLine(v1 == v2); // True
```

### Ordering

```csharp
var v1 = SemanticVersion.From("1.2.3");
var v2 = SemanticVersion.From("2.0.0");

Console.WriteLine(v1 < v2);  // True
Console.WriteLine(v1 <= v2); // True
Console.WriteLine(v2 > v1);  // True
Console.WriteLine(v2 >= v1); // True
```

## Pre-release Precedence

Pre-release versions have lower precedence than the corresponding release version.

```csharp
var preRelease = SemanticVersion.From("1.0.0-rc.1");
var release = SemanticVersion.From("1.0.0");

Console.WriteLine(preRelease < release);
// True
```

### Supported Pre-release Identifiers

```text
1.0.0-alpha
1.0.0-alpha.1
1.0.0-alpha.beta
1.0.0-beta
1.0.0-beta.2
1.0.0-beta.11
1.0.0-rc.1
1.0.0
```

Examples:

```csharp
SemanticVersion.From("1.0.0-alpha")
    < SemanticVersion.From("1.0.0-alpha.1");

SemanticVersion.From("1.0.0-alpha.1")
    < SemanticVersion.From("1.0.0-beta");

SemanticVersion.From("1.0.0-beta.2")
    < SemanticVersion.From("1.0.0-beta.11");

SemanticVersion.From("1.0.0-rc.1")
    < SemanticVersion.From("1.0.0");
```

Numeric identifiers are compared numerically according to the SemVer specification.

## Build Metadata

Build metadata is specified after a plus sign (`+`).

```text
1.0.0+build.1
1.0.0-alpha+build.42
1.0.0-rc.1+20250810
```

Build metadata is preserved during parsing and formatting:

```csharp
var version = SemanticVersion.From("1.0.0+build.42");

Console.WriteLine(version.BuildMetadata);
// build.42
```

### Comparison Behavior

According to the SemVer specification, build metadata does not affect version precedence.

```csharp
var v1 = SemanticVersion.From("1.0.0+build.1");
var v2 = SemanticVersion.From("1.0.0+build.2");

Console.WriteLine(v1 == v2);
// True
```

## Supported Version Formats

The parser supports:

```text
1
1.2
1.2.3
1.2.3-alpha
1.2.3-alpha.1
1.2.3-beta.2
1.2.3+build.42
1.2.3-rc.1+build.42
```

Missing version components default to zero:

```csharp
SemanticVersion.From("1");   // 1.0.0
SemanticVersion.From("1.2"); // 1.2.0
```
