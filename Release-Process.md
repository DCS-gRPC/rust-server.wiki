# Git Repo Version bump

* Update the `cargo.toml` to have the release version of 0.5.0
* Do a cargo build and make sure the `cargo.lock` is also updated
* Update the `CHANGELOG.md`
* Commit the changes
* Tag the commit
* Push to github with `push --tags`
* Make sure the CI process passes
