# APEX SQL release exports

APEXlang remains the authoritative source. This workflow creates disposable or versioned deployment artifacts for existing pipelines that still require full `f<ID>.sql` application exports. Never edit a generated SQL export to make an application change; update APEXlang, validate/import, then regenerate the SQL file.

## Enablement

Use this workflow only when the user explicitly requests it or the project config enables it:

```toml
[apex.release]
legacy_sql_exports = true
source_environment = "beta"
output_dir = "."
deployment_manifest = "Deployments/Deployments.txt"
include_supporting_objects = false
skip_export_date = true
```

Verify every configured directory, connection alias, workspace, and application ID before writing. `source_environment` must name a configured database environment or an app connection override. Production exports normally come from accepted BETA, not DEV.

## Promotion sequence

1. Confirm no unpromoted database source changes require a combined deployment.
2. Validate/import the authoritative APEXlang source into DEV.
3. Create rollback SQL exports before changing BETA.
4. Validate/import into BETA and verify the requested runtime properties.
5. Export full application SQL files from the accepted BETA apps.
6. Rebuild the deployment manifest in configured app order, one filename per line.
7. Verify the generated artifacts and report checksums and rollback locations.

Do not run production imports. Production remains a human/CI release action.

## SQLcl export

For each app:

```text
apex export -applicationid <ID> -exptype SQL -skipexportdate -expsupportingobjects N -dir <OUTPUT_DIR> -overwrite-files
```

Omit `-skipexportdate` only when configured false. Use `Y` for supporting objects only when explicitly configured and when the release is intended to own those database objects; the default is `N` for an APEX-only release.

The output filename is `f<ID>.sql`. Overwrite an existing release file only when the user requested regeneration or the config identifies it as managed output.

## Deployment manifest

When configured, write `deployment_manifest` with one root-relative SQL filename per line, in the same order as the configured `[[apex.applications]]` entries, for example:

```text
f152.sql
f200.sql
f300.sql
```

Do not include rollback files, database installers, ZIP files, or comments unless the existing pipeline explicitly requires them.

## Artifact verification

For every generated SQL export, verify:

- `p_default_application_id` matches the configured app ID.
- Compatibility mode matches the APEXlang application definition.
- The exported current authentication ID points to the intended embedded scheme.
- Required application static files and `#APP_FILES#` references are present.
- LANL-branded apps satisfy the LANL profile, including the configured minified-CSS policy.
- The file is nonempty and the deployment manifest names it exactly once.

Plugin/vendor minified assets are independent of an app's managed theme-CSS policy and must not be removed merely because their filenames end in `.min.css`.
