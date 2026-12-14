---
title: "Building an AOT-ready NuGet library in C# 15"
draft: false
date: "2026-12-14T00:00:00-05:00"
publishDate: "2026-12-13T12:00:00-05:00"
image: "featured.png"
featureImage: "featured.png"
categories:
  - "Development"
tags:
  - "csharp"
  - "dotnet"
  - "NuGet"
  - "Native AOT"
  - "Trimming"
slug: "aot-ready-nuget-library"
excerpt_separator: "<!--more-->"
description: "Make a small multi-targeted NuGet library work under trimming and Native AOT, with the real warnings, the fixes, the C# 15 features that compile for netstandard2.0, and a native publish that proves it."
---

**This blog was posted as part of the [C# Advent Calendar 2026](https://csadvent.christmas/). Make sure to check out everyone else's work when you're done here.**

Most of us consume NuGet packages all day and never ship one. That's fine until an app that references your shared library turns on `PublishAot` and the build fills with warnings about an assembly you wrote.

This post takes a small library, makes it trim- and Native AOT-compatible, and proves it by publishing a native app against the packed package. Along the way, C# 15 gets tested against `netstandard2.0`, where I wasn't sure it would compile.

<!--more-->

Everything here was run with .NET SDK 11.0.101 on Windows 11 (Arm64). Compiler and SDK output is real, with file paths shortened and repeated lines cut.

## What AOT-ready means for a library

Native AOT compiles an app and its dependencies to native code at publish time. There's no JIT at run time, and code the compiler can't see being used gets trimmed away. Reflection over types the compiler never saw can fail in the published app.

An app author finds out at publish. A library author has to find out earlier. The .NET SDK gives a library two tools for that:[^aot-analyzers][^trim-libs]

- Roslyn analyzers that flag risky calls while you build the library.
- A test app that publishes with the library rooted, so the real AOT compiler analyzes every method.

The analyzers are fast but can't see into your dependencies. The test app is the one that counts.

## The library

The sample is `Codebytes.JsonFeed`, a reader for [JSON Feed](https://www.jsonfeed.org/version/1.1/) documents. It reads a subset of the format and doesn't validate it, which is enough for this post. JSON is where most libraries first meet an AOT warning. The first cut is what most of us would write:

```csharp
public static class JsonFeedReader
{
    private static readonly JsonSerializerOptions s_options = new JsonSerializerOptions
    {
        PropertyNamingPolicy = JsonNamingPolicy.SnakeCaseLower,
    };

    public static JsonFeed Parse(string json) =>
        JsonSerializer.Deserialize<JsonFeed>(json, s_options)
            ?? throw new FormatException("The document is not a JSON Feed.");

    public static T? GetExtension<T>(this JsonFeedItem item, string name)
    {
        if (item.Extensions is null || !item.Extensions.TryGetValue(name, out JsonElement value))
        {
            return default;
        }

        return value.Deserialize<T>(s_options);
    }
}
```

`GetExtension<T>` reads publisher extensions, which are objects the library can't know the type of ahead of time. Keep that method in mind. It's the one a source generator can't fix.

## Multi-target, then turn on the analyzers

The library targets `net11.0`, `net10.0`, and `netstandard2.0`. One property opts in to all of the analysis: `IsAotCompatible` turns on the trim, single-file, and AOT analyzers.[^aot-analyzers] My first attempt set it unconditionally, and the SDK told me what to write instead:

```text
warning NETSDK1210: IsAotCompatible and EnableAotAnalyzer are not supported for the target framework. Consider multi-targeting to a supported framework to enable ahead-of-time compilation analysis, and set IsAotCompatible only for the supported frameworks. For example:
warning NETSDK1210: <IsAotCompatible Condition="$([MSBuild]::IsTargetFrameworkCompatible('$(TargetFramework)', 'net8.0'))">true</IsAotCompatible> [TargetFramework=netstandard2.0]
```

AOT analysis needs `net8.0` or later. The `netstandard2.0` build gets no analysis at all, which is the reason to multi-target. An app on .NET 10 or 11 picks the newer asset, and that asset is the one the analyzers checked.

Setting the property doesn't make the code compatible. It's a promise, and the analyzers start holding you to it.

## Fix what you can

With the condition in place, `dotnet build` reports two warnings on each `JsonSerializer` call:

```text
JsonFeedReader.cs(14,13): warning IL2026: Using member 'System.Text.Json.JsonSerializer.Deserialize<TValue>(String, JsonSerializerOptions)' which has 'RequiresUnreferencedCodeAttribute' can break functionality when trimming application code. ...

JsonFeedReader.cs(14,13): warning IL3050: Using member 'System.Text.Json.JsonSerializer.Deserialize<TValue>(String, JsonSerializerOptions)' which has 'RequiresDynamicCodeAttribute' can break functionality when AOT compiling. ... Use System.Text.Json source generation for native AOT applications.
```

`IL2xxx` warnings come from trim analysis and `IL3xxx` from AOT analysis. Both say the same thing: the API's author marked it unsafe for this deployment model, and the message carries their advice. Here the advice is source generation.[^stj-sourcegen] Declare a context for the types the library owns:

```csharp
[JsonSourceGenerationOptions(PropertyNamingPolicy = JsonKnownNamingPolicy.SnakeCaseLower)]
[JsonSerializable(typeof(JsonFeed))]
internal sealed partial class JsonFeedJsonContext : JsonSerializerContext;
```

Then pass its metadata instead of options:

```csharp
public static JsonFeed Parse(string json) =>
    JsonSerializer.Deserialize(json, JsonFeedJsonContext.Default.JsonFeed)
        ?? throw new FormatException("The document is not a JSON Feed.");
```

The warnings on `Parse` are gone. The context is `internal`, so none of this leaks into the public API, and it compiles for `netstandard2.0` too.

## Annotate what you can't

`GetExtension<T>` is different. The caller chooses `T`, so the library can't generate metadata for it. There are two honest options, and I took both.

First, add an overload where the caller supplies the metadata, the same shape System.Text.Json uses:

```csharp
public static T? GetExtension<T>(this JsonFeedItem item, string name, JsonTypeInfo<T> typeInfo) =>
    item.Extensions is not null && item.Extensions.TryGetValue(name, out JsonElement value)
        ? value.Deserialize(typeInfo)
        : default;
```

Second, keep the reflection overload for callers who aren't trimming, and say so in a way the tools understand:

```csharp
#if NET
    [RequiresUnreferencedCode("Reflection-based JSON. Use the overload that takes a JsonTypeInfo<T>.")]
    [RequiresDynamicCode("Reflection-based JSON. Use the overload that takes a JsonTypeInfo<T>.")]
#endif
    public static T? GetExtension<T>(this JsonFeedItem item, string name) =>
        item.Extensions is not null && item.Extensions.TryGetValue(name, out JsonElement value)
            ? value.Deserialize<T>(s_reflectionOptions)
            : default;
```

The attributes silence the warning inside the method and move it to each caller. That's the point. An app gets a warning only on the specific method it called, with your message attached.[^trim-libs]

There is a boundary here. The `#if NET` guard is there because the attributes don't exist in .NET Standard 2.0, so the `netstandard2.0` asset ships without them. An app on .NET 8 or 9 restores that asset. When I built one that calls the reflection overload, it got no warning, while the same code on .NET 10 got both `IL2026` and `IL3050`. If you have consumers on those versions, add a `net8.0` target so they get an annotated asset.

What I'd avoid is `[UnconditionalSuppressMessage]`, which hides the warning without fixing anything.

After both changes, the build is clean on all three targets.

## C# 15 in a multi-targeted library

The language version follows the target framework. With the .NET 11 SDK, `netstandard2.0` defaults to C# 7.3, `net10.0` to 14.0, and `net11.0` to 15.0, so the same file compiles under three language versions. The usual answer is one line in the project file:

```xml
<LangVersion>15.0</LangVersion>
```

Be clear about what that is. The docs say that using a C# version newer than the one associated with your target framework isn't supported.[^langversion] It's also what a great many multi-targeted libraries do. In practice, syntax-only features work, and features that need runtime support fail with a compiler error. You're relying on the compiler to tell you, so build every target on every change.

One C# 15 change is aimed squarely at this situation. Non-virtual static members in interfaces used to require runtime support, which ruled out `netstandard2.0`. In C# 15 they don't.[^csharp15][^static-interface] The library uses it to put filter factories on the interface they belong to:

```csharp
public interface IFeedItemFilter
{
    bool Include(JsonFeedItem item);

    static IFeedItemFilter Tagged(params string[] tags) => new TagFilter(tags);

    static IFeedItemFilter Since(DateTimeOffset cutoff) => new SinceFilter(cutoff);
}
```

A caller writes `feed.ItemsMatching(IFeedItemFilter.Tagged("dotnet"))`. Before C# 15, I'd have added a separate static class just to hold those two methods for the older target. With `LangVersion` 14.0, the `netstandard2.0` build fails:

```text
error CS9327: Feature 'static members in interfaces' is not available in C# 14.0. Please use language version 15.0 or greater. [TargetFramework=netstandard2.0]
```

With 15.0 it compiles. Instance methods with a body and `static abstract` members still need the runtime, and fail with `CS8701` and `CS8919`.

I didn't want to guess about the rest of the C# 15 list, so I compiled a small file per feature against all three targets:

| Feature                              | `netstandard2.0` | `net10.0` | `net11.0` |
| ------------------------------------ | ---------------- | --------- | --------- |
| Non-virtual static interface members | Yes              | Yes       | Yes       |
| Collection expression arguments      | Yes              | Yes       | Yes       |
| Extension indexers                   | Yes              | Yes       | Yes       |
| Labeled `break` and `continue`       | Yes              | Yes       | Yes       |
| Union types                          | No               | No        | Yes       |
| Closed hierarchies                   | No               | No        | Yes       |

Unions and closed hierarchies need types that only ship in .NET 11, such as `System.Runtime.CompilerServices.IUnion`. A union would have been a nice return type for `Parse`, but not in a library that still serves .NET 10.

The library uses one more feature from the top half. Collection expression arguments let the tag filter pick its comparer inline:

```csharp
private readonly HashSet<string> _tags = [with(StringComparer.OrdinalIgnoreCase), .. tags];
```

That table is what this SDK did on my machine, not a support statement.

## Prove it with a native publish

The analyzers passed. That isn't proof. The analyzers aren't guaranteed to produce the complete set of warnings, and publishing a test app with the library rooted is the approach that finds them all.[^erhardt]

The docs use a `ProjectReference`. I reference the packed package instead, so the test also covers what a consumer gets. Pack into a folder:

```bash
dotnet pack src/Codebytes.JsonFeed -c Release -o artifacts/packages
```

A `nuget.config` at the root of the sample adds that folder as a source:

```xml
<configuration>
  <config>
    <add key="globalPackagesFolder" value=".packages" />
  </config>
  <packageSources>
    <add key="local" value="artifacts/packages" />
  </packageSources>
</configuration>
```

The `globalPackagesFolder` line matters. NuGet caches a package by ID and version, so if you repack 1.0.0 with a fix, restore gives you the old bits. A per-sample folder you can delete is less disruptive than [clearing NuGet caches](/posts/clearing-nuget-caches/).

The test app:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFrameworks>net10.0;net11.0</TargetFrameworks>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <PublishAot>true</PublishAot>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Codebytes.JsonFeed" Version="1.0.0" />
    <TrimmerRootAssembly Include="Codebytes.JsonFeed" />
  </ItemGroup>

</Project>
```

Three lines do the work:

- `PublishAot` runs the real AOT compiler at publish.
- `TrimmerRootAssembly` tells it to analyze the whole library, not only the methods the app happens to call.
- `TreatWarningsAsErrors` turns the trim and AOT warnings into a failed publish, which is what CI needs.

The app parses a feed, filters it, and reads an extension through its own source-generated context. It checks the result and exits with a non-zero code if the filter or the extension gave the wrong answer. Publish it, then run the native executable:

```bash
dotnet publish test/AotSmoke -c Release -f net11.0
```

```text
  AotSmoke -> test\AotSmoke\bin\Release\net11.0\win-arm64\AotSmoke.dll
  Generating native code
  AotSmoke -> test\AotSmoke\bin\Release\net11.0\win-arm64\publish\
```

```text
> test\AotSmoke\bin\Release\net11.0\win-arm64\publish\AotSmoke.exe
Chris Ayers: 2 items
2026-12-14 Building an AOT-ready NuGet library in C# 15 (12 min)
```

No warnings, and the same result with `-f net10.0`. Native AOT publish on Windows needs the Visual Studio C++ build tools.[^aot-prereq]

## What a failing package looks like

To see the other side, I packed the first cut, with reflection and no `IsAotCompatible`, as version 0.9.0 and published an app against it. The app built with no warnings. Publish said this:

```text
Codebytes.JsonFeed.dll : warning IL2104: Assembly 'Codebytes.JsonFeed' produced trim warnings. For more information see https://aka.ms/il2104
Codebytes.JsonFeed.dll : warning IL3053: Assembly 'Codebytes.JsonFeed' produced AOT analysis warnings.
```

Those two lines are all a consumer sees by default: your assembly's name and no detail. Publishing again with `-p:TrimmerSingleWarn=false` expands them into the individual warnings, which here pointed at `JsonFeedReader.Parse` and the serializer call inside it. That's enough to file a useful issue. It isn't something the consumer can fix.

The publish still succeeded, and then the executable failed on its first call:

```text
Unhandled exception. System.InvalidOperationException: Reflection-based serialization has been disabled for this application. Either use the source generator APIs or explicitly configure the 'JsonSerializerOptions.TypeInfoResolver' property.
   at System.Text.Json.JsonSerializer.Deserialize[TValue](String, JsonSerializerOptions)
   at Codebytes.JsonFeed.JsonFeedReader.Parse(String)
```

That's the bug report you'd get. The fixed package, used the wrong way, gives the consumer something better. Calling the reflection overload of `GetExtension<T>` from the test app fails the build with my message in it:

```text
Program.cs(36,5): error IL2026: Using member 'Codebytes.JsonFeed.JsonFeedReader.GetExtension<T>(JsonFeedItem, String)' which has 'RequiresUnreferencedCodeAttribute' can break functionality when trimming application code. Reflection-based JSON. Use the overload that takes a JsonTypeInfo<T>.
```

## Wrapping up

- Multi-target, and include at least one target at `net8.0` or later so the analyzers have something to check.
- Set `IsAotCompatible` with the framework condition, and fix or annotate every `IL2xxx` and `IL3xxx` warning.
- Prefer source generation for JSON. Where the caller owns the type, accept a `JsonTypeInfo<T>`.
- Raise `LangVersion` knowingly. It isn't a supported configuration, and the compiler is your safety net.
- Publish a rooted test app against the package with `PublishAot`, and treat warnings as errors.

I left out package metadata, package validation, and publishing to nuget.org. Those are a post of their own.

The sample has the library, the test app, and the first cut that fails. It's in the [blog-samples repository](https://github.com/codebytes/blog-samples/tree/main/aot-ready-nuget-library).

Thanks for reading, and happy C# Advent.

[^aot-analyzers]: Microsoft Learn, [Native AOT deployment: AOT-compatibility analyzers](https://learn.microsoft.com/dotnet/core/deploying/native-aot/#aot-compatibility-analyzers).

[^trim-libs]: Microsoft Learn, [Prepare .NET libraries for trimming](https://learn.microsoft.com/dotnet/core/deploying/trimming/prepare-libraries-for-trimming).

[^stj-sourcegen]: Microsoft Learn, [How to use source generation in System.Text.Json](https://learn.microsoft.com/dotnet/standard/serialization/system-text-json/source-generation).

[^langversion]: Microsoft Learn, [Configure C# language version](https://learn.microsoft.com/dotnet/csharp/language-reference/configure-language-version).

[^csharp15]: Microsoft Learn, [What's new in C# 15](https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-15).

[^static-interface]: Microsoft Learn, [interface: Static interface members and runtime support](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/interface#static-interface-members-and-runtime-support).

[^erhardt]: Eric Erhardt, [How to make libraries compatible with native AOT](https://devblogs.microsoft.com/dotnet/creating-aot-compatible-libraries/), November 30, 2023.

[^aot-prereq]: Microsoft Learn, [Native AOT deployment: Prerequisites](https://learn.microsoft.com/dotnet/core/deploying/native-aot/).
