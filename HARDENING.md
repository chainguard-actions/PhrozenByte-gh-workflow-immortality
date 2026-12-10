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
index 87b82a8..b266d2d 100644
--- a/action.yml
+++ b/action.yml
@@ -58,7 +58,7 @@ runs:
         REPOS: ${{ inputs.repos }}
         NO_REPO_NAMES: ${{ inputs.no_repo_names }}
         VERBOSE: ${{ inputs.verbose }}
-      run: ${GITHUB_ACTION_PATH}/gh-workflow-immortality.sh
+      run: '"${GITHUB_ACTION_PATH}/gh-workflow-immortality.sh"'
 
 branding:
   icon: activity

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** prior-fix

**Notes:**

I re-applied the previous harden's change to action.yml. The run step now calls "${GITHUB_ACTION_PATH}/gh-workflow-immortality.sh" with the path in double quotes, so bash keeps it as one word even if it contains spaces. The step uses bash, so a POSIX-quoted path is correct. All inputs were already passed through env:, so nothing else needed changing. I didn't run the action or any tests after the edit.

