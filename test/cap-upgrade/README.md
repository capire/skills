# Report reader tests

Run with Node.js 22+ and an existing cds-dk installation containing `yaml@2`:

```sh
CAP_UPGRADE_TEST_DK=/path/to/cds-dk node --test test/cap-upgrade/read-report.test.mjs
```

The suite creates disposable fixtures, checks report schemas, catalogue joins, paging and project confinement, and removes its fixtures afterward. One concurrent-path-replacement check is Linux-only. These tests do not run a project upgrade or establish agent workflow effectiveness.
