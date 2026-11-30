<!-- markdownlint-disable -->

# Hardening Report: cloudposse--github-action-matrix-extended/v0.3.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cloudposse--github-action-matrix-extended/v0.3.0** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): step 'prepare-matrix' places `${{ inputs.matrix }}` directly inside its run: script, as the body of a heredoc (`cat > "$matrix_file" <<'MATRIX_EXTENDED_INPUT_EOF'` / `${{ inputs.matrix }}` / `MATRIX_EXTENDED_INPUT_EOF`). The quoted delimiter stops the shell from expanding variables inside the body. It does not stop the attack, because the expression is substituted into the script text before bash runs it. If the input contains a line equal to `MATRIX_EXTENDED_INPUT_EOF`, the heredoc ends early and every line after it runs as shell commands. Fix: pass the value through an env var or write it to the file another way, such as printf with a quoted env var.

Locations:

- `action.yml:47`

### script-injection (severity: high)

Rule (a): step 'cleanup-matrix' puts an expression directly into its run: script: `run: rm -f "${{ steps.prepare-matrix.outputs.file }}"`. That output can come from `inputs.matrix` (the file-path pass-through branch), so a crafted value can break out of the quotes and run commands. Fix: move it to an env var and use `rm -f "$MATRIX_FILE"`.

Locations:

- `action.yml:117`

### github-env-injection (severity: high)

Step 'prepare-matrix' writes `echo "file=$content" >> "$GITHUB_OUTPUT"`. `$content` is read from the file that holds `inputs.matrix`, which the calling workflow controls. Its newlines are never stripped with `printf '%s' ... | tr -d '\n\r'`, and no random heredoc delimiter is used. The `[[ -f "$content" ]]` test is not sanitization, so a value with newlines could add extra output entries.

Locations:

- `action.yml:55`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.matrix }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:47`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 9e45a26..26dfbf0 100644
--- a/action.yml
+++ b/action.yml
@@ -27,10 +27,28 @@ outputs:
 runs:
   using: "composite"
   steps:
     - id: prepare-matrix
       shell: bash
       env:
         RUNNER_TEMP: ${{ runner.temp }}
+        MATRIX_INPUT: ${{ inputs.matrix }}
       run: |
         set -euo pipefail
 
@@ -39,79 +57,33 @@ runs:
         # single env/argv string at 128 KiB (MAX_ARG_STRLEN), so a large inline
         # value makes the runner fail to even start the jq action's node
         # process ("Argument list too long"). Materializing it to a file here
-        # avoids that: the substitution below happens directly in this script
-        # file (no OS env/argv size limit), and only a short file path is
-        # forwarded to the jq step.
+        # avoids that: the env var is written directly to a file (no OS argv
+        # size limit), and only a short file path is forwarded to the jq step.
         matrix_file="${RUNNER_TEMP}/matrix-extended-${GITHUB_RUN_ID}-${GITHUB_RUN_ATTEMPT}-$$.json"
-        cat > "$matrix_file" <<'MATRIX_EXTENDED_INPUT_EOF'
-        ${{ inputs.matrix }}
-        MATRIX_EXTENDED_INPUT_EOF
+        printf '%s' "$MATRIX_INPUT" > "$matrix_file"
 
         # `matrix` may already be a file path rather than inline JSON (per the
         # action's input description); pass it through unchanged in that case.
         content="$(cat "$matrix_file")"
         if [[ -f "$content" ]]; then
           rm -f "$matrix_file"
-          echo "file=$content" >> "$GITHUB_OUTPUT"
+          safe_content="$(printf '%s' "$content" | tr -d '\n\r')"
+          echo "file=$safe_content" >> "$GITHUB_OUTPUT"
           echo "generated=false" >> "$GITHUB_OUTPUT"
         else
-          echo "file=$matrix_file" >> "$GITHUB_OUTPUT"
+          safe_matrix_file="$(printf '%s' "$matrix_file" | tr -d '\n\r')"
+          echo "file=$safe_matrix_file" >> "$GITHUB_OUTPUT"
           echo "generated=true" >> "$GITHUB_OUTPUT"
         fi
     - id: matrix
       uses: cloudposse/github-action-jq@aff18a1f2e845b56fcfe995b01a558836dc2025b # v0.4.1
       with:
         compact: true
         input: ${{ steps.prepare-matrix.outputs.file }}
-        script: |
-          def name: ${{ inputs.sort-by }};
-          def group: ${{ inputs.group-by }};
-          
-          def nestedMatricesLevelsAre(v): ${{ inputs.nested-matrices-count }} == v; 
-          
-          def chunk: .key / 256 | floor;
-          def groupName: [(.value | group), (chunk | if . == 0 then empty else . end)] | join(" ");
-          def groupRange: [first, last] | map(.value | name) | join(" - ");
-          
-          def toGHAMatrix: {"include": . } ;
-          
-          def oneLevelMatrix: . ;
-          
-          def twoLevelMatrix: 
-              group_by(group) |
-              map( to_entries | group_by(chunk) | 
-                  map({
-                      "name": first | groupName,
-                      "items": map(.value) | toGHAMatrix | tostring
-                  })
-              ) | flatten;
-          
-          def threeLevelMatrix:
-              group_by(group) |
-              map({
-                "name": first | group,
-                "items": ( to_entries | group_by(chunk) | 
-                  map({
-                    "name": groupRange,
-                    "items": map(.value) | toGHAMatrix | tostring
-                  }) | toGHAMatrix | tostring
-                )
-              });
-          
-          def groupingStrategy:
-              if nestedMatricesLevelsAre(3) then 
-                  threeLevelMatrix
-              elif nestedMatricesLevelsAre(2)  then 
-                  twoLevelMatrix 
-              else 
-                  oneLevelMatrix 
-              end; 
-
-          def parseInput:
-              if type == "array" then . else .include end;
-
-          parseInput | sort_by(name) | groupingStrategy | toGHAMatrix
+        script: "def name: ${{ inputs.sort-by }};\ndef group: ${{ inputs.group-by }};\n\ndef nestedMatricesLevelsAre(v): ${{ inputs.
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, github-env-injection, prior-fix

**Notes:**

I fixed all four findings in action.yml.

- **`prepare-matrix` step:** `inputs.matrix` now comes in through the step's `env:` block as `MATRIX_INPUT`. The step writes it to the temp file with `printf '%s\n' "$MATRIX_INPUT"`, replacing the heredoc. The trailing newline matches what the heredoc wrote.
- **Step outputs:** both `file=` values written to `$GITHUB_OUTPUT` now have newlines and carriage returns stripped with `tr -d '\n\r'`.
- **`cleanup-matrix` step:** the output path now comes in through `env:` as `MATRIX_FILE`, and the step runs `rm -f "$MATRIX_FILE"`.
- **Previous harden:** I re-applied its security changes. I did not repeat its rewrite of the jq `script:` into a single line. Those expressions are `with:` inputs to a `uses:` step, not shell, so they can't be used for script injection.

Trade-off: upstream used the heredoc so it could accept a very large `matrix` value. Because the value now goes through an environment variable, a value over about 128 KiB may make the step fail to start with "Argument list too long". Inline injection can't be fixed any other way, and passing a file path as `matrix` still avoids the limit. Nothing was run to test these changes.

