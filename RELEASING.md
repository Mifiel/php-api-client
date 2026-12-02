---
releasing_schema: 1
repo: Mifiel/php-api-client
default_branch: master
owners: ["@genaromadrid"]
packages:
  - id: api-client
    name: mifiel/api-client
    path: "."
    registry: packagist
    registry_url: https://packagist.org
    visibility: public
    version_files:
      - path: src/Version.php
        const: STRING
    changelog:
      path: CHANGELOG.md
      format: keep-a-changelog
    tag:
      pattern: "v{version}"
      annotated: true
      signed: true
release_tool:
  name: manual
  mode: pr-only
  commands:
    prepare: []
    verify:
      - ["composer", "validate", "--no-check-publish"]
      - ["php", "vendor/bin/phpunit", "--exclude-group", "internet"]
publish:
  mode: tag-push
  trigger: tag
  environment: null
secrets: []
bot:
  registry_credentials: none
---

# Releasing mifiel/api-client

Packagist pulls the tag. There is no publish workflow. No GitHub environment gates Packagist (`publish.environment` is null).

## Steps

1. Open a bump PR that updates `src/Version.php` (`Version::STRING`) and `CHANGELOG.md`.
2. Squash-merge that PR.
3. On the merge commit, a maintainer runs:

```sh
git tag -s vX.Y.Z -m "mifiel/api-client X.Y.Z" && git push origin vX.Y.Z
```

4. Confirm the version on packagist.org. Auto-update is currently off, so a maintainer may need to click Update.
5. Create an immutable GitHub Release.

Never delete or move a pushed tag.

## Secrets and 2FA

- No `PACKAGIST_TOKEN` anywhere: not in repository, organization, or environment secrets.
- Packagist 2FA is required for every maintainer.
- Packagist updates only through the official Packagist GitHub hook/integration, never a webhook that uses a user API token.
