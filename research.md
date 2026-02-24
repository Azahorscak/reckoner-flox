# Reckoner Flox Build Research

## Objective

Build [reckoner](https://github.com/FairwindsOps/reckoner) as a shippable binary using [flox](https://flox.dev), so that machines with only flox installed can build, install, and run reckoner without needing Go, Helm, or any other toolchain pre-installed. The [flox-md](https://github.com/Azahorscak/flox-md) repository is used as a reference pattern.

---

## 1. Reckoner Overview

**Repository:** https://github.com/FairwindsOps/reckoner
**Language:** Go (98.6% of codebase)
**Latest Release:** v6.2.0 (August 2025)
**License:** Apache 2.0

### What It Does

Reckoner is a CLI tool that acts as a helper for Helm. It allows users to declaratively install and manage multiple Helm chart releases from a single configuration file (`course.yml`). Key subcommands include:

| Command | Purpose |
|---|---|
| `plot` | Install helm releases |
| `template` | Generate helm chart templates (dry-run) |
| `diff` | Compare defined releases vs. cluster state |
| `lint` | Validate course file structure |
| `update` | Install/upgrade releases only when changes exist |
| `import` | Generate release configs from existing deployments |
| `version` | Display version info |

### Go Version

Go **1.20** as specified in `go.mod`.

### Module Path

```
github.com/fairwindsops/reckoner
```

---

## 2. Reckoner Build System

### Makefile

The existing build uses a standard Go Makefile:

```makefile
GOCMD=GO111MODULE=on go
GOBUILD=$(GOCMD) build
BINARY_NAME=reckoner
COMMIT := $(shell git rev-parse HEAD)
VERSION := "0.0.0"

build:
	$(GOBUILD) -o $(BINARY_NAME) -ldflags "-X main.version=$(VERSION) -X main.commit=$(COMMIT) -s -w" -v

build-linux:
	CGO_ENABLED=0 GOOS=linux GOARCH=amd64 $(GOBUILD) -o $(BINARY_NAME) -ldflags "-X main.version=$(VERSION) -X main.commit=$(COMMIT) -s -w" -v
```

Key build characteristics:
- **CGO_ENABLED=0** for cross-compilation targets (fully static binary)
- **ldflags** inject `main.version` and `main.commit` at build time
- **`-s -w`** strips debug info and DWARF symbols for smaller binaries
- **`//go:embed`** directive in `main.go` embeds `pkg/course/coursev2.schema.json` into the binary

### main.go Entry Point

```go
//go:embed pkg/course/coursev2.schema.json
var courseSchema []byte

var version = "0.0.0"
var commit = "n/a"

func main() {
    cmd.Execute(version, commit, courseSchema)
}
```

### Build Artifacts

The primary artifact is a single statically-linked Go binary (`reckoner`). The `FROM scratch` Dockerfile confirms zero OS-level runtime dependencies for the binary itself.

### GoReleaser

Releases are automated via `.goreleaser.yml`:
- Builds for Linux, Darwin, Windows across amd64, arm, arm64
- Docker multi-arch images (amd64, arm64v8, armv7)
- Cosign signing of checksums and Docker images

---

## 3. Reckoner Dependencies

### Build-Time Dependencies

| Dependency | Purpose |
|---|---|
| Go 1.20+ | Compiler toolchain |
| git | Required for `go build` (commit hash embedding, go-git dependency) |

### Go Module Dependencies (Direct)

| Module | Version | Purpose |
|---|---|---|
| `spf13/cobra` | v1.6.1 | CLI command framework |
| `spf13/pflag` | v1.0.5 | CLI flag parsing |
| `go-git/go-git/v5` | v5.6.0 | Git operations (clone charts from git repos) |
| `k8s.io/client-go` | v0.26.2 | Kubernetes client |
| `k8s.io/api` | v0.26.2 | Kubernetes API types |
| `k8s.io/apimachinery` | v0.26.2 | Kubernetes API machinery |
| `sigs.k8s.io/controller-runtime` | v0.14.5 | Kubernetes controller runtime |
| `Masterminds/semver/v3` | v3.2.0 | Semantic version parsing |
| `fatih/color` | v1.14.1 | Terminal color output |
| `imdario/mergo` | v0.3.13 | Struct/map merging |
| `xeipuuv/gojsonschema` | v1.2.0 | JSON schema validation |
| `gopkg.in/yaml.v3` | v3.0.1 | YAML parsing |
| `stretchr/testify` | v1.8.2 | Testing (dev only) |

Plus ~60 indirect dependencies (crypto, protobuf, kubernetes utilities, etc.).

### Runtime Dependencies

| Dependency | Required | Purpose |
|---|---|---|
| **Helm >= 3.0.0** | Yes | Reckoner shells out to the `helm` binary for chart operations |
| **kubectl / kubeconfig** | Yes | Kubernetes cluster access (via kubeconfig file) |
| **git** | Optional | Only needed if cloning charts from git repositories |

This is critical: **reckoner calls `helm` as an external process**. The Go binary itself is statically linked, but it requires `helm` to be on `$PATH` at runtime.

---

## 4. Flox-md Reference Pattern

**Repository:** https://github.com/Azahorscak/flox-md

### Project Structure

```
flox-md/
├── .flox/
│   ├── .gitattributes        # Marks manifest.lock as generated
│   ├── .gitignore            # Ignores run/, cache/, lib/, log/
│   ├── env/
│   │   ├── manifest.toml     # Core flox configuration
│   │   └── manifest.lock     # Locked dependency versions
│   └── env.json              # Environment metadata (name, version)
├── FLOX.md                   # Source content
└── README.md
```

### manifest.toml Structure

The manifest.toml is the core configuration file with these sections:

```toml
# Header
version = 1

# Development/build-time dependencies
[install]
bat.pkg-path = "bat"
glow.pkg-path = "glow"
ripgrep.pkg-path = "ripgrep"

# Environment variables
[vars]
FLOX_MD_VERSION = "1.0.0"

# Activation hooks (displayed on `flox activate`)
[hook]
on-activate = '''
  echo "Build commands:"
  echo "  flox build flox-md"
'''

# Shell functions available in the environment
[profile]
common = '''
  test_package() { ... }
  publish_docs() { ... }
'''

# Build definitions
[build.flox-md]
description = "Comprehensive Flox environment creation guide"
version = "1.0.0"
runtime-packages = ["bat", "glow", "ripgrep", "fzf", "less"]
command = '''
  set -euo pipefail
  mkdir -p "$out"/{bin,share/doc/flox-md}
  # ... create scripts, copy resources ...
  chmod +x "$out/bin/flox-md"
'''

# Target platforms
[options]
systems = ["x86_64-linux", "aarch64-linux", "x86_64-darwin", "aarch64-darwin"]
```

### Key Patterns from flox-md

1. **`[install]`** section declares packages available during development and build
2. **`[build.<name>]`** section defines a buildable target:
   - `command` is a bash script that runs during `flox build`
   - `$out` is the output directory (nix store path) where artifacts go
   - `runtime-packages` lists packages bundled with the built artifact
3. **`[options].systems`** declares supported target architectures
4. **`[vars]`** sets environment variables available during build and activation
5. **Output structure** follows standard conventions: `$out/bin/` for executables, `$out/share/` for data
6. **Build workflow:** `flox activate` -> `flox build <target>` -> `./result-<target>/bin/<binary>`
7. **Publishing:** `flox publish <target>` to make it installable via `flox install <org>/<pkg>`

### env.json

```json
{
  "name": "flox-md",
  "version": 1
}
```

### .flox/.gitignore

```
run/
cache/
lib/
log/
!env/
```

---

## 5. Key Differences: flox-md vs. Reckoner Build

| Aspect | flox-md | Reckoner |
|---|---|---|
| Language | Bash scripts | Go |
| Build complexity | Copy files + create scripts | Full Go compilation with ldflags |
| Build deps | None (just file copying) | Go compiler, git |
| Runtime deps | bat, glow, ripgrep, fzf, less | **helm** (external binary) |
| Embedded resources | None | `coursev2.schema.json` via `//go:embed` |
| CGO | N/A | Disabled (`CGO_ENABLED=0`) |
| Binary type | Shell scripts | Statically-linked Go binary |

The reckoner build is more complex because:
1. It requires a Go toolchain in `[install]`
2. It needs the full reckoner source code available during build
3. Go modules need to be fetched (network access during build, or vendored)
4. Version/commit info needs to be injected via ldflags
5. The runtime needs `helm` available on `$PATH`

---

## 6. Challenges and Considerations

### Source Code Availability

The `[build]` command runs in the context of the flox environment's project directory. Reckoner source code needs to be present. Options:
- **Git submodule**: Add reckoner as a git submodule in this repo
- **Git clone in build script**: Clone reckoner during the build step
- **Vendored source**: Copy reckoner source directly into this repo

**Recommendation:** Use a git submodule pointing to a specific reckoner release tag. This keeps the source pinned and versioned without bloating this repo.

### Go Module Dependencies in Nix/Flox Builds

Flox builds run in a sandboxed nix environment. By default, network access may be restricted during build. Options for handling Go module downloads:
- **`go mod vendor`**: Vendor all dependencies ahead of time so no network access is needed during build
- **Nix `buildGoModule`** pattern: Use a fixed-output derivation hash for the module cache (this is the standard nix pattern for Go)
- **Pre-download in build script**: If the flox build sandbox allows network access, `go mod download` during the build step

**Recommendation:** Vendor dependencies (`go mod vendor`) as the most portable approach. This ensures the build works offline and doesn't depend on sandbox network policies.

### Helm as a Runtime Dependency

Reckoner shells out to `helm`. The flox package must ensure helm is available at runtime. In the flox manifest, this means listing `helm` (or `kubernetes-helm`) in `runtime-packages` for the build target.

### Version Injection

The Go build uses ldflags to inject version and commit. The flox build command needs to:
1. Determine the version (from git tag, env var, or hardcoded)
2. Determine the commit hash
3. Pass them via `-ldflags "-X main.version=... -X main.commit=..."`

### Cross-Platform Support

Reckoner supports Linux and macOS on amd64 and arm64. The flox `[options].systems` should match:
```toml
systems = ["x86_64-linux", "aarch64-linux", "x86_64-darwin", "aarch64-darwin"]
```

### Go Embed Directive

The `//go:embed pkg/course/coursev2.schema.json` directive means the schema file must be present at the expected path relative to `main.go` during compilation. This works automatically as long as the source tree is intact.

---

## 7. Proposed Flox Manifest Structure

Based on the flox-md pattern adapted for a Go project:

```toml
# Reckoner - Helm release manager built with Flox
version = 1

[install]
# Build-time dependencies
go.pkg-path = "go"
go.pkg-version = "1.20"
git.pkg-path = "git"
gnumake.pkg-path = "gnumake"

# Runtime dependency (also needed for testing during dev)
kubernetes-helm.pkg-path = "kubernetes-helm"

[vars]
RECKONER_VERSION = "6.2.0"

[hook]
on-activate = '''
  echo "Reckoner Flox Build Environment"
  echo "================================"
  echo ""
  echo "Build commands:"
  echo "  flox build reckoner    - Build the reckoner binary"
  echo ""
  echo "After building:"
  echo "  ./result-reckoner/bin/reckoner version"
'''

[profile]
common = '''
  test_build() {
    echo "Building reckoner..."
    if flox build reckoner; then
      echo "Build successful!"
      ./result-reckoner/bin/reckoner version
    else
      echo "Build failed"
      return 1
    fi
  }
'''

[build.reckoner]
description = "Declarative Helm release manager"
version = "6.2.0"
runtime-packages = ["kubernetes-helm"]
command = '''
  set -euo pipefail

  echo "Building Reckoner..."

  # Navigate to reckoner source
  cd reckoner

  # Set build variables
  VERSION="${RECKONER_VERSION:-6.2.0}"
  COMMIT="$(git rev-parse HEAD 2>/dev/null || echo 'flox-build')"

  # Build the binary (CGO disabled for static linking)
  CGO_ENABLED=0 go build \
    -o "$out/bin/reckoner" \
    -ldflags "-X main.version=${VERSION} -X main.commit=${COMMIT} -s -w" \
    -v .

  echo "Reckoner ${VERSION} built successfully"
'''

[options]
systems = ["x86_64-linux", "aarch64-linux", "x86_64-darwin", "aarch64-darwin"]
```

---

## 8. Proposed Directory Structure

```
reckoner-flox/
├── .flox/
│   ├── .gitattributes
│   ├── .gitignore
│   ├── env/
│   │   ├── manifest.toml      # Flox build configuration
│   │   └── manifest.lock       # Locked dependencies (generated)
│   └── env.json                # Environment metadata
├── reckoner/                    # Git submodule -> FairwindsOps/reckoner @ v6.2.0
│   ├── main.go
│   ├── go.mod
│   ├── go.sum
│   ├── vendor/                  # Vendored Go modules (if using vendor approach)
│   ├── pkg/
│   │   ├── course/
│   │   │   └── coursev2.schema.json
│   │   ├── helm/
│   │   ├── reckoner/
│   │   └── secrets/
│   ├── cmd/
│   └── ...
├── research.md                  # This file
└── README.md
```

---

## 9. Build and Distribution Workflow

### For Developers (Building Locally)

```bash
# Clone this repo
git clone <this-repo> && cd reckoner-flox

# Initialize submodule
git submodule update --init

# Enter flox environment (installs Go, git, helm, etc.)
flox activate

# Build reckoner
flox build reckoner

# Test the binary
./result-reckoner/bin/reckoner version
```

### For End Users (After Publishing)

```bash
# Install reckoner from flox catalog
flox install <org>/reckoner

# Use reckoner (helm is bundled as a runtime dependency)
reckoner plot course.yml
```

### For CI/CD

```bash
# Install flox, then:
flox build reckoner
# Binary is at ./result-reckoner/bin/reckoner
```

---

## 10. Open Questions for Implementation

1. **Go module fetching in sandbox**: Does the flox build sandbox allow network access for `go mod download`? If not, vendoring is mandatory.
2. **Go version availability**: Is `go` 1.20 available in the flox/nixpkgs catalog, or do we need a different version? (Go 1.20 is older; 1.21+ may be the minimum available.)
3. **Submodule vs. source copy**: Git submodules add complexity. An alternative is to clone reckoner at a pinned tag during the build step (if network is available) or to copy the source directly.
4. **Helm version pinning**: Which version of helm should be bundled? Reckoner requires Helm 3.x but doesn't specify a maximum version.
5. **Testing in build**: Should the flox build also run `go test` before producing the binary, or just compile?
6. **kubectl bundling**: Should `kubectl` also be included as a runtime dependency, or is that the user's responsibility?

---

## 11. Summary

Reckoner is a statically-compiled Go binary with one critical runtime dependency: `helm`. The flox build pattern from flox-md translates well to this use case with these adaptations:

- **`[install]`**: Add `go`, `git`, and `kubernetes-helm` as development/build dependencies
- **`[build.reckoner]`**: Write a build command that runs `go build` with appropriate ldflags
- **`runtime-packages`**: Include `kubernetes-helm` so the built package ships with helm
- **Source management**: Use a git submodule or vendored source at a pinned release tag
- **Vendoring**: Use `go mod vendor` to eliminate network dependency during build

The end result is a flox package where `flox build reckoner` produces a working binary that bundles both reckoner and helm, requiring nothing but flox on the target machine.
