# Decision: @prospeo/prospeo-mcp-server (via npx): FAIL

- **Date:** 2026-12-10
- **Category:** MCP Server
- **Request:** `claude mcp add prospeo --env PROSPEO_API_KEY=... -- npx -y @prospeo/prospeo-mcp-server`
- **Version checked:** 1.1.1 (npm latest; the request itself pins no version)
- **Verdict:** FAIL
- **Confidence:** High for the hard fail (it follows from the install command). Low for the package's own risk profile, which was not fully researched.
- **JSON applied:** None. Request denied.
- **Re-vet date:** None. FAIL decisions do not expire.

## Rationale
1. **Hard fail: npx execution.** Org policy bans `npx` as an MCP install method. `npx -y` downloads and runs the latest published tarball on every launch with no pinning or integrity check, which is the pattern in the MarkItDown removal and the SANDWORM_MODE campaign.
2. **Redundant.** The org's synced `prospeo` plugin already connects to Prospeo's vendor-hosted HTTP MCP endpoint (`https://mcp.prospeo.io`). Users sign in with their own Prospeo account, so there is no local package and no API key in shell history or config.

## Observed package facts (npm registry)
- Maintainers: apoorva@prospeo.io, jon@prospeo.io, guido@prospeo.io (vendor domain, org-backed)
- Repo: github.com/prospeo-v2/prospeo-mcp-server
- First published 2026-04-15; last modified 2026-10-13
- No new-maintainer hard fail: the package is about 8 months old and is published by the vendor's own staff.

## Not checked
No CVE search, source or dependency audit, or egress review was run. The npx hard fail decides the verdict regardless of those results.

## Path to approval
Use the existing `prospeo` plugin (hosted HTTP). If a local server is truly needed, resubmit with a global npm install pinned to an exact version, or a SHA-pinned Docker image, for a full review.
