# Renovate runtime catalogs

Renovate reports a pnpm catalog entry as `pnpm.catalog.<name>` and cannot tell whether a published package uses it at runtime. The shared preset (`github>anolilab/renovate-config`) only marks majors of `dependencies` and `peerDependencies` as breaking, so a runtime dependency declared through a catalog would release as a minor.

This step generates a Renovate preset that closes that gap. It finds every catalog entry that a published workspace package (one without `private: true`) references from `dependencies`, `peerDependencies` or `optionalDependencies`, and writes one rule per catalog that gives its major updates the `BREAKING CHANGE` commit body.

## Setup

1. Generate the preset from the repository root:

    ```sh
    node <(curl -fsSL https://raw.githubusercontent.com/anolilab/workflows/main/step/renovate-runtime-catalogs/sync.mjs) --mode write
    ```

2. Extend it in `.github/renovate.json5`, after the shared preset:

    ```json5
    {
        extends: ["github>anolilab/renovate-config", "local>OWNER/REPO//.github/renovate/runtime-catalogs"],
    }
    ```

3. Check it in CI, after `step/setup` (it needs `pnpm`):

    ```yaml
    - name: "Check the runtime catalog preset"
      uses: "anolilab/workflows/step/renovate-runtime-catalogs@<sha>" # <version>
    ```

    The check fails when a published package starts or stops using a catalog entry at runtime. Run step 1 again and commit the result.

## Inputs

| Input             | Default                                  | Description                                                                               |
| ----------------- | ---------------------------------------- | ----------------------------------------------------------------------------------------- |
| `mode`            | `check`                                  | `check` fails when the preset is missing or stale, `write` regenerates it.                |
| `output`          | `.github/renovate/runtime-catalogs.json` | Path of the generated preset, relative to `cwd`.                                          |
| `include-private` | `false`                                  | Also count packages with `private: true`, for repositories that release private packages. |
| `cwd`             | `.`                                      | Workspace root.                                                                           |

The check compares content, not text, so the file can be formatted by prettier.
