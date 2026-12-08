# GitHub App Token Action

This GitHub Action exchanges GitHub App credentials for a short-lived (one hour) installation access token. It signs an app JWT with the app's private key and calls `POST /app/installations/{installation_id}/access_tokens`, the same exchange the Security Token Service performs for the `github` scope.

```yml
- name: Exchange GitHub App credentials for an installation token
  id: app-token
  uses: hkust-contrib/actions/github-app-token@latest
  with:
    client_id: ${{ steps.credentials.outputs.client_id }}
    private_key: ${{ steps.credentials.outputs.private_key }}
    installation_id: ${{ steps.credentials.outputs.installation_id }}
    repositories: infrastructure spectre
    permissions: '{"contents":"read","pull_requests":"write"}'
```

Subsequent steps can then use the token via the `GITHUB_TOKEN` environment variable or `${{ steps.app-token.outputs.token }}`.

## Inputs

| Name | Required | Default | Description |
| --- | --- | --- | --- |
| `client_id` | yes | | Client ID of the GitHub App, used as the issuer of the app JWT. The numeric App ID also works. |
| `private_key` | yes | | Private key of the GitHub App in PEM format (PKCS#1 or PKCS#8). Literal `\n` sequences are accepted. |
| `installation_id` | yes | | ID of the GitHub App installation to issue the token for. |
| `repositories` | no | all | Comma or whitespace separated repository names to restrict the token to. |
| `permissions` | no | all | JSON object of permissions to restrict the token to. |
| `export_variable` | no | `GITHUB_TOKEN` | Environment variable to populate with the token. Set to an empty string to skip exporting. |
| `github_api_url` | no | `${{ github.api_url }}` | Base URL of the GitHub REST API. |

## Outputs

| Name | Description |
| --- | --- |
| `token` | Installation access token. |
| `expires_at` | ISO 8601 timestamp at which the token expires. |

The token, and the intermediate app JWT, are registered as secrets so they are masked in logs.
