With the update on 20191018 I made some breaking changes to the configuration.

## Am I affected?

You are affected if you
- ...configured anything in `projectFilter`
- ...used sound alerts (`linkToFailureSound`)

## Upgrade guide

- Rename `prohjctFilter` to `projectConfig`
- Remove `linkToFailureSound` from global configuration and configure `soundAlerts` inside `projectConfig` accordingly. See https://github.com/timoschwarzer/gitlab-monitor/blob/master/CONFIGURATION.md for more information