# The images the build runs outside compose.yaml and cmd/api/Dockerfile, each
# pinned to a digest. This file is never built: it's here so Dependabot, which
# reads Dockerfiles (.github/dependabot.yml), keeps these pins current too.
# scripts/image.sh prints one by its name (the AS name), for the Makefile and
# the workflows; docs/pins_test.go checks no pinned image is written
# anywhere Dependabot doesn't look.

# The docs site's renderer (make docs).
FROM pandoc/core:3.14@sha256:f6c6e92d8b150cc1e106e0fbdf2697dea179c737c99c8dbf36caa907b7ba7e73 AS pandoc

# The API spec's linter and renderer (make spec, spec-lint, docs).
FROM redocly/cli:2.87.0@sha256:7c66f62d9416d49a348f50abfe573328a679ab725d5d64187bc8a0c61bc24f67 AS redocly

# Linters for the shell scripts and the GitHub workflows (make lint).
FROM koalaman/shellcheck:v0.12.0@sha256:58f379f5dc85dd049c9795f66706745f7cf9c8638f5149f4a5b87c0d42de4149 AS shellcheck
FROM rhysd/actionlint:1.7.12@sha256:b1934ee5f1c509618f2508e6eb47ee0d3520686341fec936f3b79331f9315667 AS actionlint

# feature:release
# The release image's SBOM generator (BuildKit's --sbom; the Release workflow).
FROM docker/buildkit-syft-scanner:stable-1@sha256:a190379321cf51fba8c284a1834555b55e7bf58d577d574db23370461defc430 AS syft
# end feature:release
