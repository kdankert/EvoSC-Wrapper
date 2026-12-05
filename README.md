# EvoSC workspace

A thin workspace for developing EvoSC-next together with the sibling repositories it depends on. It is not a product repository: it holds the files that tie the clones together.

## Layout

```
EvoSC-Wrapper/
├─ EvoSC-next/        clone of EvoEsports/EvoSC-next
├─ ManiaTemplates/    clone of EvoEsports/ManiaTemplates
├─ GbxRemote.Net/     clone of EvoEsports/GbxRemote.Net
├─ slnsync/           clone of the slnsync tool
├─ EvoSC.Local.props  local mode (see below)
├─ EvoSC-Wrapper.slnx aggregate solution of all projects
├─ slnsync.xml        configuration for keeping the aggregate solution in sync
└─ hooks/pre-push     blocks pushes that contain local-mode references
```

The clones are ignored by this repository (`.gitignore`); each one has its own history and remote.

## Aggregate solution

`EvoSC-Wrapper.slnx` lists the projects of all clones so they open together in one IDE window. [slnsync](https://github.com/kdankert/slnsync) keeps it in sync with each clone's own solution file in both directions; its configuration is `slnsync.xml`. Restore the tool with `dotnet tool restore`.

## Local mode

When `EvoSC.Local.props` exists next to a repository, the repository imports it (from its `Directory.Build.targets`). For every `PackageReference` whose package id is listed in the file, the package is replaced by a `ProjectReference` to the sibling project. A change in ManiaTemplates or GbxRemote.Net is then picked up by an EvoSC-next build without packing or publishing.

- **It is on whenever the file exists.** Builds print warning `EVOREPO002` listing the replaced packages, because such a build says nothing about what CI does.
- **Switch it off for one build:** `dotnet build -p:EvoSCLocal=false`. Do this before pushing to check that the repository builds from published packages.
- **Switch it off for good:** move the file out of the way.
- **Add a sibling project:** add an `EvoSCLocalProject` entry (package id and project path) to `EvoSC.Local.props`.
- **CI never uses it:** with `CI=true`, building fails with `EVOREPO001` while local mode is on. To reproduce a CI build inside the workspace, use `CI=true dotnet build -p:EvoSCLocal=false`. Committed project files must never reference projects outside their own repository.

## Getting a sibling change into CI

CI restores the published packages, so a change in a sibling reaches EvoSC-next's CI only through a release:

1. Merge the change on the sibling's `evosc-next` branch.
2. Tag it with the next prerelease version (for example `6.0.0-alpha.2`); the sibling's release workflow publishes it to nuget.org.
3. Raise the version in EvoSC-next's `Directory.Packages.props`, in the same pull request as the change that needs it.

`dotnet build -p:EvoSCLocal=false` shows whether the referenced version is published: the restore fails until it is.

## Push guard

`hooks/pre-push` refuses to push commits that contain a `ProjectReference` pointing outside its repository, or a committed `EvoSC.Local.props`. Install it in each clone:

```
git -C EvoSC-next config core.hooksPath ../hooks
git -C ManiaTemplates config core.hooksPath ../hooks
git -C GbxRemote.Net config core.hooksPath ../hooks
```
