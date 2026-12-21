# Ballerina workspace detection fixtures

Layouts for testing how the integration platform console tells a Ballerina workspace from a single package on import.

| Folder | Layout | Expected |
|---|---|---|
| `pkg-with-helper/` | package with a nested helper package | single package |
| `deep-workspace/` | workspace whose package is two levels down | workspace |
| `flat-workspace/` | workspace whose package is one level down | workspace |
| `plain-pkg/` | plain package | single package |
