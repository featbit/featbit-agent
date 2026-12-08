# Development

This document provides a guide on how to develop the application on your local computer.

## FeatBit.EvaluationServer.Streaming

The FeatBit Agent relies on the `FeatBit.EvaluationServer.Streaming` NuGet package, which is packaged from
the [Evaluation Server Project](https://github.com/featbit/featbit/tree/main/modules/evaluation-server).

If you need to build and reference this package locally, follow these steps:

1. From the FeatBit repository root, pack Domain, Infrastructure, and Streaming with the same version. Set the version using `-p:PackageVersion`, for example `6.1.4` for a release or `6.1.4-local.1` for a local iteration.
   ```powershell
   Set-Location modules/evaluation-server
   $packageVersion = '6.1.4'
   $localNuGet = 'D:\Local Nuget'
   foreach ($project in 'Domain', 'Infrastructure', 'Streaming') {
       dotnet pack "src/$project/$project.csproj" -c Release "-p:PackageVersion=$packageVersion" -o $localNuGet
       if ($LASTEXITCODE -ne 0) { throw "Packing $project failed" }
   }
   ```

2. Add the local NuGet source if it is not already configured:
   ```powershell
   dotnet nuget add source "D:\Local Nuget" --name LocalNuget
   ```

Once you have completed these steps, you can update the `FeatBit.EvaluationServer.Streaming` package version in the
FeatBit Agent project to use the locally built package.

## Multi-platform builds

```bash
# Build for multiple architectures
docker buildx build --platform linux/amd64,linux/arm64 -t featbit-agent:latest .

# Push to registry
docker buildx build --platform linux/amd64,linux/arm64 -t your-registry/featbit-agent:latest --push .
```

### Debugging Commands

```bash
# Check container status
docker ps

# View application logs
docker logs -f featbit-agent

# Execute commands inside container
docker exec -it featbit-agent sh

# Check health status
docker exec featbit-agent curl http://localhost:6100/health/readiness

# Inspect container configuration
docker inspect featbit-agent
```
