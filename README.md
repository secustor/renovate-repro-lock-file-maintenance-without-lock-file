# Reproduction: lock file maintenance waits for a package file without a lock file

Reproduction for [renovatebot/renovate#48539](https://github.com/renovatebot/renovate/pull/48539).

## Current behavior

The lock file maintenance branch updates `package-lock.json` (`ms` 2.0.0 to 2.1.3).
With `minimumReleaseAgePackageManagerSync`, npm enforces the minimum release age itself, so the npm lock file maintenance update does not wait for a release timestamp.

Renovate also creates a lock file maintenance update for `mise.toml`, although this repository has no `mise.lock`.
That update changes nothing, has no release timestamp, and keeps the `renovate/stability-days` status check of the branch pending:

```
Marking 1 release(s) as pending, as they do not have a releaseTimestamp and we're running with minimumReleaseAgeBehaviour=timestamp-required
```

## Expected behavior

A package file without a lock file does not hold back the lock file maintenance branch, so `renovate/stability-days` passes.

## Files

- `package.json` and `package-lock.json`: an npm project whose lock file is out of date
- `mise.toml`: a mise config without `mise.lock`
- `renovate.json`: lock file maintenance with `minimumReleaseAge` and `minimumReleaseAgePackageManagerSync`
