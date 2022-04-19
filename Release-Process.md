# Introduction

Following is the process for creating a release of DCS-gRPC. I am documenting it here for my own purposes since my memory sucks but also so that others know the process so they can create their own releases. It can also serve as a guide for automating the release process.

## Git Repo Version Bump

First we need to update all the files in the git repo for the next release. For an example commit with all these changes see [this commit](https://github.com/DCS-gRPC/rust-server/commit/882d36b19d0646b4d8b9e7d1e51a4df9202b4a8e)

* Update the `cargo.toml` to have the next release version
* Do a cargo build and make sure the `cargo.lock` is also updated
* Update the `CHANGELOG.md` so that the latest `Unreleased` header is has the new release number and date for all the changes.
* Commit the changes
* Tag the commit
* Push to github with `push --tags`
* Make sure the CI process passes

## Create a release zip

Create the actual zip that we will upload to the github release and which users will download.

### Create the directory structure

Create the directory structure for the release that will contain all the files that get copied into the DCS Saved Games folder. If you have a previous release then copying and pasting the previous release is an easy way to do this.

```
Docs
  DCS-gRPC
    Protos
Missions
Mods
  tech
    DCS-gRPC
Scripts
  DCS-gRPC
  Hooks
Tools
  DCS-gRPC
    Protos
```

### Copy the code into the release folder

* Run `cargo build --release` to create the release version of the dcs_grpc.dll file.
* Copy `dcs_grpc.dll` and `dcs_grpc.pdb` from the `target\release` folder into the release `Mods\tech\DCS-gRPC` folder
* Copy the contents of the `lua` folder into the release `Scripts` folder.

## Create a release announcement

Create the release on Github

* Copy the previous releae announcement