This page details which ConfigGen v1 features are supported in ConfigGen v2.

## Runners
| Feature | Sub-feature | Supported | Notes |
| --- | --- | --- | --- |
| Console app | basic console runner  | **NO** | planned |
| - | `--error-on-warnings` | **NO** | planned |
| - | `--error-on-file-changed` | **NO** | planned |
| - | `--flat-output` | **NO** | planned |
| - | `--machine-suffix` | **NO** | planned |
| - | `--inhibit-write` | **NO** | planned |
| - | `--write-unchanged` | **NO** | planned |
| NAnt build task | -  | **NO** | no support planned |

## Settings
| Feature | Sub-feature | Supported | Notes |
| --- | --- | --- | --- |
| .csv file support | - | **NO** | planned |
| .xls / .xlsx file support | - | **NO** | planned |
| Filtering | `--local-only` | **NO** | planned |
| - | `--generate-specified-only` | **NO** | planned |
| - | `--filter-machines-regex` | **NO** | planned |

## Templating
| Feature | Sub-feature | Supported | Notes |
| --- | --- | --- | --- |
| .xml file support | basic templating | **YES** | - |
| - | applyWhen attribute | **YES** | in development |
| - | Apply When/ElseWhen/Else elements | **NO** | in development |
| - | RemoveAttributeFromParent element | **NO** | no support planned |
| - | `--pretty-print` | **NO** | planned |
| - | `--remove-root-element` | **NO** | planned |