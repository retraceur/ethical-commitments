# How to sign

Signing is voluntary. Please read the [commitments](README.md) first.

1. **Fork** this repository to your personal account or organisation. Keep the fork public.
2. At the root of your fork, choose *Add file* → *Create new file* and name it `signature.json`.
3. Paste the example below, then replace the name and GitHub login with yours.
4. Commit to the default branch. That commit is your signature.

```json
{
  "$schema": "https://raw.githubusercontent.com/retraceur/ressources/refs/heads/main/schemas/retraceur-commitment.json",
  "schema_version": 1,
  "charter": "retraceur-ethical-commitments",
  "charter_version": "1.0.0",
  "contributor": {
    "name": "First & Last Names",
    "github": "username"
  },
  "commitment": true
}
```

The `$schema` line lets editors such as VS Code suggest and check the fields.

## Fields

| Field | Required | Value |
| --- | --- | --- |
| `schema_version` | yes | `1` |
| `charter` | yes | `retraceur-ethical-commitments` |
| `charter_version` | yes | Version shown in the README |
| `contributor.name` | yes | Your name or your organisation’s |
| `contributor.github` | yes | Login of the account owning the fork |
| `commitment` | yes | `true` |
| `adopted_on` | no | Date, `YYYY-MM-DD` |
| `projects` | no | List of project URLs |

## Keep it valid

- Do not edit `README.md`: your signature applies to the official text.
- When a new version is published, read it, sync your fork and update `charter_version`.
- Once signed, your fork has diverged from the original. In **Sync fork**, choose **Update branch**. Never choose **Discard commits**: it would erase your signature.
- To withdraw, delete `signature.json` or your fork.

A signature is a personal commitment. It is not a certification or an endorsement by Retraceur.
