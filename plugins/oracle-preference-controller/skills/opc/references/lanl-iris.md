# LANL Universal Theme / Iris profile

Use this profile only when the user explicitly identifies a new or existing application as a LANL application, or the project/app config sets `branding = "lanl_iris"`. Never infer LANL branding from a workspace, schema, repository name, or connection.

## New-application decision

When creating or onboarding an APEX application and neither the app nor project default defines branding, ask:

> Is this a LANL application that should use the LANL Universal Theme / Iris profile?

Record the answer as `branding = "lanl_iris"` or `branding = "none"` in the applicable `[[apex.applications]]` entry. A project-wide value may instead be recorded in `[apex.defaults]` when the user says it applies to every app.

## Profile contract

For `lanl_iris` applications:

- Require APEX 26.1 or later.
- Use Universal Theme 42 with the current Iris style.
- Use application compatibility mode 26.1 unless the user explicitly requires a lower tested mode.
- Keep every branding dependency in application static files so a full application SQL export is self-contained.
- Do not create runtime references to workspace static files.
- Keep application-specific CSS separate from `lanl-main.css` and load it afterward.

The OPC skill ships these source assets under `assets/lanl-iris/`:

- `lanl-main.css`
- `LANL Logo White.png`
- `ADS Acronym Internal Sub Brand White@3x.png`
- `header-logo.html`
- `global-page-footer.html`
- `ASSET-NOTICE.md`

Copy the three CSS/image assets into the app's APEXlang `shared-components/static-files/` directory and declare them in `shared-components/static-files.apx` with their exact filenames. Use the supplied HTML as composition reference for the app logo and Global Page footer.

## References

Use application-file URLs:

```text
#APP_FILES#lanl-main#MIN#.css
#APP_FILES#LANL Logo White.png
#APP_FILES#ADS Acronym Internal Sub Brand White@3x.png
```

The app CSS list should load the LANL base before app-specific CSS:

```text
#APP_FILES#lanl-main#MIN#.css
#APP_FILES#my-application#MIN#.css
```

Before import, search the app source for `#WORKSPACE_FILES#` and `#WORKSPACE_IMAGES#` branding references and convert only the LANL theme/logo/footer references to `#APP_FILES#`. Do not rewrite unrelated workspace assets without approval.

## Minified CSS policy

When `explicit_minified_theme_css = false` (the LANL profile default):

- Track and install only `lanl-main.css`.
- Keep the URL token `#APP_FILES#lanl-main#MIN#.css`.
- Do not declare or embed `lanl-main.min.css`.
- Remove an existing explicit `lanl-main.min.css` only from apps in the approved scope.
- Never remove minified CSS owned by plugins, vendors, or unrelated application features.
- After DEV/BETA import and SQL export, verify that the live application and release SQL omit the explicit LANL minified file.

If the user explicitly chooses `explicit_minified_theme_css = true`, require a reviewed matching minified asset and verify it is rebuilt from the readable source before import.

## Verification

Validate APEXlang, import only with explicit approval, and verify:

- Universal Theme / Iris is current.
- Compatibility mode matches the configured value.
- The readable LANL CSS and both logos exist as application static files.
- No LANL branding runtime reference uses workspace files.
- The release SQL contains the selected static-file policy and correct current authentication.
