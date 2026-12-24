Release procedure
=================

This document describes how to release a new version of contour-plus.

Versioning
----------

Follow [semantic versioning 2.0.0][semver] to choose the new version number.

Prepare change log entries
--------------------------

Add notable changes since the last release to [CHANGELOG.md](CHANGELOG.md).
It should look like:

```markdown
(snip)
## [Unreleased]

### Added
- Implement ... (#35)

### Changed
- Fix a bug in ... (#33)

### Removed
- Deprecated `-option` is removed ... (#39)

(snip)
```

Bump version
------------

Releases are made by GitHub Actions when a change to [TAG](TAG) is merged into the `main` branch.
The version comes only from this file. The `vX.Y.Z` git tag is created by the release for reference and is
not used to decide anything, so do not push it by hand.

1. Determine a new version number. Then set `VERSION` variable.

    ```console
    # Set VERSION and confirm it. It should not have "v" prefix.
    $ VERSION=x.y.z
    $ echo $VERSION
    ```

2. Make a branch to release

    ```console
    $ git checkout main
    $ git pull
    $ git checkout -b "bump-$VERSION"
    ```

3. Edit `CHANGELOG.md` for the new version ([example][]).
4. Edit `README.md` for the new version ([readme-example][]) if needed.
5. Write the new version to `TAG`.

    ```console
    $ echo $VERSION > TAG
    ```

6. Commit the change and push it.

    ```console
    $ git commit -a -m "Bump version to $VERSION"
    $ git push -u origin HEAD
    $ gh pr create -f
    ```

7. Merge this branch.

When the change reaches `main`, the [release workflow](.github/workflows/release.yaml) first checks with
[hack/release-check](hack/release-check/main.go) whether `ghcr.io/cybozu-go/contour-plus:<TAG>` is already
published, and releases only if it is not, so a published image tag is never pushed again. If the check
cannot tell, the workflow fails. The release tests and builds the container image, pushes it as `<TAG>`,
signs it with [cosign][] (keyless), pushes it as `latest`, and creates a GitHub release, which creates the
`vX.Y.Z` tag on the merge commit.

If a release job fails, "Re-run failed jobs" runs it again with the earlier check, so it pushes the same
version again. "Re-run all jobs" checks again and skips a version that was already pushed.

Do not push the `vX.Y.Z` tag by hand. If it already exists at another commit, the GitHub release fails
after the image is pushed. Delete the tag and use "Re-run failed jobs".

You can check the signature of an image with cosign v3 or later, without logging in.
cosign v2 does not find signatures made by cosign v3, which the release workflow uses:

```console
$ cosign verify ghcr.io/cybozu-go/contour-plus:$VERSION \
    --certificate-identity https://github.com/cybozu-go/contour-plus/.github/workflows/release.yaml@refs/heads/main \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

[semver]: https://semver.org/spec/v2.0.0.html
[example]: https://github.com/cybozu-go/etcdpasswd/commit/77d95384ac6c97e7f48281eaf23cb94f68867f79
[readme-example]: https://github.com/cybozu-go/contour-plus/commit/858163c5bee47fbf9f5fe2f2a28c7b997e23d7da
[cosign]: https://docs.sigstore.dev/cosign/signing/overview/
