# Releases and image tags

A release is a git tag `vX.Y.Z` on a commit of the `eks` branch. Pushing the
tag runs the `images` workflow, which builds the three EKS demo images from the
tagged commit (linux/amd64, one image manifest each) and publishes them under
that tag:

```
ghcr.io/csantanapr/always-on-agent/openclaw-gateway:vX.Y.Z
ghcr.io/csantanapr/always-on-agent/openclaw-actor:vX.Y.Z
ghcr.io/csantanapr/always-on-agent/openclaw-dashboard:vX.Y.Z
```

The packages are public, so no login is needed to pull. Each release page lists
the three images by tag and digest, and the Agent Substrate version they
embed (`kubectl-ate`).

## Install from a tag

Name the tag, then pin by digest. An actor snapshot needs a pinned image, so a
tag by itself is not enough on a running cluster.

```
TAG=v1.1.0
for i in gateway actor dashboard; do
  docker buildx imagetools inspect ghcr.io/csantanapr/always-on-agent/openclaw-$i:$TAG \
    --format '{{.Manifest.Digest}}'
done
```

Use `...:$TAG@sha256:<digest>` wherever the installer takes an image.
To move to a later release, change `TAG` and read the digests again. The
`eks-agent-substrate` installer does this for you through its `OPENCLAW_TAG`
setting.

The manifests under `manifests/eks/` change between tags. Take the manifests and
the images from the same tag.

## Tags the workflow publishes

| Trigger | Image tags |
|---|---|
| push to `eks` (build files changed) | `eks-<12-char commit>`, `eks` |
| push of a tag `v*` | `<tag>` only |

- A tag build never pushes `eks` or `eks-<commit>`, so the digest behind an
  existing `eks-<commit>` tag never changes.
- A tag whose image already exists in GHCR fails the build. Cut a new tag
  instead of reusing one.
- A tag build rebuilds from the tagged commit. The branch build for that commit
  may not exist, because the workflow only runs on the `eks` push when build
  files changed. Because the tag build is a rebuild, its digests differ from
  the `eks-<commit>` images of the same commit.
- The tagged commit must be on `eks`; otherwise the build fails.

## Cut a release

1. Merge what the release needs into `eks`, and let the branch build finish.
2. Tag the commit, with an annotated tag, and push the tag by itself:

   ```
   git tag -a v1.2.0 <commit> -m v1.2.0
   git push origin v1.2.0
   ```

3. Wait for the `images` run on the tag to pass. Read the three digests from
   the run summary or with the command above.
4. Create the GitHub release for the tag. List the three images by tag and
   digest, and the Agent Substrate version.
