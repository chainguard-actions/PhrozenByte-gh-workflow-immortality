<!-- markdownlint-disable -->

# Hardening Report: PhrozenByte--gh-workflow-immortality/v1.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **PhrozenByte--gh-workflow-immortality/v1.2.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 87b82a8..8b1ad1c 100644
--- a/action.yml
+++ b/action.yml
@@ -1,6 +1,5 @@
 name: GitHub Workflow Immortality
 description: Keeps cronjob based triggers of GitHub workflows alive.
-
 inputs:
   secret:
     description: Personal access token of the executing GitHub user
@@ -41,10 +40,26 @@ inputs:
     description: Prints a list of issued GitHub API requests
     required: false
     default: false
-
 runs:
   using: composite
   steps:
     - name: Run gh-workflow-immortality.sh
       shell: bash
       env:
@@ -59,7 +74,6 @@ runs:
         NO_REPO_NAMES: ${{ inputs.no_repo_names }}
         VERBOSE: ${{ inputs.verbose }}
       run: ${GITHUB_ACTION_PATH}/gh-workflow-immortality.sh
-
 branding:
   icon: activity
   color: gray-dark

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** prior-fix

**Notes:**

I checked action.yml and gh-workflow-immortality.sh again and found nothing to fix. No ${{ }} expression appears in run:, and every input goes to the script through env:. The script uses `set -euo pipefail`, quotes its variables, splits list inputs one per line with a while-read loop, and never uses eval or writes to GITHUB_OUTPUT, GITHUB_ENV or GITHUB_PATH. The action has no uses: references and no container images, so there was nothing to pin.

The previous patch was cut off: its hunk header says 16 lines were added, but the diff only shows blank lines being removed. I couldn't see what those 16 lines were, so I didn't guess at them and re-add them.

The one change I made is to quote the script path in run: (`"${GITHUB_ACTION_PATH}/gh-workflow-immortality.sh"`), so the path stays one word if it contains spaces. This doesn't change how the action behaves. Nothing was run to test it.

