# Thingstead.Aspire.Hosting.Expo

Helpers to integrate Expo with Aspire hosting.

## Overview

This project provides a small library with helpers to add an Expo frontend as a container resource to an Aspire distributed application. It packages small runtime assets (a `Dockerfile`, an entrypoint script and optional instrumentation) into the NuGet package so consumers only need to point at their local project folder as the Docker build context.

The project produces a NuGet package and the repository contains GitHub Actions workflows that apply semantic versioning and publish packages to GitHub Packages.

## Usage

Typical usage is to create an `ExpoOptions` instance, point `BuildContext` at your Expo project's folder, and call `AddExpo(...)` on your distributed application builder. The library will register an HTTP endpoint, set environment variables used by the packaged Dockerfile and provide a command to generate/open a QR code for the published URL.

Example (conceptual):

```csharp
var expoOptions = new ExpoOptions
{
    ResourceName = "expo",
    BuildContext = "../MyExpoApp",
    UriCallback = () => "https://example.com",
    Port = 8082,
    TargetPort = 8082
};

builder.AddExpo(expoOptions);
```

The library is intentionally lightweight; `AddExpo` accepts a consumer-supplied build context and supplies the packaged `Dockerfile` as the override Dockerfile path so COPY instructions targeting the entrypoint and instrumentation succeed even when the consumer doesn't include those files.

## Consuming the package

The release workflow publishes new versions of `Thingstead.Aspire.Hosting.Expo` to Thingstead’s GitHub Packages NuGet feed. For versions published before the transfer, keep the original feed in your existing configuration or use the package attached to the corresponding [GitHub release](https://github.com/Thingstead/Thingstead.Aspire.Hosting.Expo/releases).

1. Copy [NuGet.config.template](NuGet.config.template) into the consuming project as `NuGet.config`, or merge its source and package mapping into your existing configuration.
2. Configure credentials for the `github` source locally or through CI secrets. For a local restore, use a GitHub username and a classic personal access token with `read:packages`.
3. Once the version you need is available on the configured feed, set `PACKAGE_VERSION` to that version, then run:

```bash
dotnet add package Thingstead.Aspire.Hosting.Expo --version "$PACKAGE_VERSION"
dotnet restore
```

## How the Dockerfile and entrypoint work

- `Dockerfile` (packaged and embedded): the project includes a small Node-based image that installs dependencies and runs `npx expo start` exposing the configured port. The library ships this `Dockerfile` as an embedded resource and sets it as the override dockerfile path when building the consumer project.

- `docker-entrypoint.sh` (packaged and embedded): the entrypoint script starts the Expo packager, waits until the packager HTTP endpoint is reachable (polling for readiness), and then waits for the packager process. The extension will ensure this script is present in the build context so Docker `COPY` instructions referencing it succeed.

When `AddExpo` runs it extracts the embedded resources to a temporary directory and then either points Docker at the consumer's build context directly or creates a temporary merged context containing the consumer files plus the embedded `docker-entrypoint.sh` (if they are missing from the consumer's folder). This ensures the packaged `Dockerfile` can `COPY` these files during `docker build`.

Files are extracted to `$(Temp)/aspire-expo-resources/<assemblyName>` and the library attempts to set the executable bit on Unix-like systems for the entrypoint script.

## Project layout and important files

- `Dockerfile` — Node-based image used for development and packaging; embedded into the NuGet package.
- `docker-entrypoint.sh` — Entrypoint script that launches the Expo packager and waits for readiness.
- `ExpoOptions.cs` — Options POCO used by `AddExpo` (BuildContext, Port, TargetPort, UriCallback).
- `Extensions/ExpoResourceBuilderExtensions.cs` — Extension methods that add/configure the Expo container resource and register the QR generation command.
- `Utils/FileHelpers.cs` — Helpers used for extracting embedded resources and copying directories.
- `Utils/QrUtil.cs` — QR generation helper used by the `WithQrCommand` command.

## Running tests

Run tests locally with:

```bash
dotnet test Thingstead.Aspire.Hosting.Expo.Tests
```

The test project includes unit tests that exercise `ExpoOptions`, `FileHelpers`, `QrUtil` and private helpers on `ExpoResourceBuilderExtensions` via reflection so the library doesn't need to pull in runtime infrastructure.

## Contributing

See `CONTRIBUTING.md` for contribution guidelines, testing instructions, and release details.
