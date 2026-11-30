<!-- markdownlint-disable -->

# Hardening Report: cloudposse--github-action-matrix-extended/v0.2.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cloudposse--github-action-matrix-extended/v0.2.1** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): step 'prepare-matrix' puts `${{ inputs.matrix }}` straight into the run: script (line 47, inside the `cat > "$matrix_file" <<'MATRIX_EXTENDED_INPUT_EOF'` heredoc). The expression is filled in before bash parses the script, so quoting the heredoc delimiter does not protect it. If the input contains a line reading MATRIX_EXTENDED_INPUT_EOF, the heredoc ends there and every line after it runs as a shell command. Fix: pass the input through an env: variable and write it with printf '%s' "$MATRIX" > "$matrix_file".

Locations:

- `action.yml:47`

### script-injection (severity: high)

Rule (a): step 'cleanup-matrix' interpolates an expression directly into the run: script: `run: rm -f "${{ steps.prepare-matrix.outputs.file }}"`. That output can be the matrix input itself (when the input is a file path), so it is workflow-controlled. Fix: pass it through an env: variable and use "$MATRIX_FILE".

Locations:

- `action.yml:117`

### github-env-injection (severity: high)

Step 'prepare-matrix' writes `echo "file=$content" >> "$GITHUB_OUTPUT"`. `$content` comes straight from inputs.matrix, and no `printf '%s' ... | tr -d '\n\r'` strip is applied before the write. A value with embedded newlines can add extra output keys.

Locations:

- `action.yml:55`

### unpinned-uses (severity: high)

action.yml references an action by a mutable tag instead of a full commit SHA: `uses: cloudposse/github-action-jq@v0`.

Locations:

- `action.yml:62`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.matrix }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:47`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 4738dc1..1f31c62 100644
--- a/action.yml
+++ b/action.yml
@@ -1,5 +1,5 @@
 name: 'Matrix extended'
-description: Overcome limitations of GitHub Action\u0027s matrixes using a workaround with reusable workflows and nested matrices
+description: Overcome limitations of GitHub Action's matrixes using a workaround with reusable workflows and nested matrices
 author: hello@cloudposse.com
 branding:
   icon: 'wind'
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
 
@@ -43,75 +61,30 @@ runs:
         # file (no OS env/argv size limit), and only a short file path is
         # forwarded to the jq step.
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
       uses: cloudposse/github-action-jq@v0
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
+        script: "def name: ${{ inputs.sort-by }};\ndef group: ${{ inputs.group-by }};\n\ndef nestedMatricesLevelsAre(v): ${{ inputs.nested-matrices-count }} == v; \n\ndef chunk: .key / 256 | floor;\ndef groupName: [(.value | group), (chunk | if . == 0 then empty else . end)] | join(\" \");\ndef
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, github-env-injection, unpinned-uses, prior-fix

**Notes:**

I fixed the findings in action.yml:
- The prepare-matrix step now gets inputs.matrix through an env: variable (MATRIX_INPUT) and writes it with printf '%s\n'. The expression is no longer inside the heredoc. Keeping the trailing newline matches what the heredoc wrote.
- Before writing file= to GITHUB_OUTPUT, the value is stripped of newlines with tr -d '\n\r'.
- The cleanup-matrix step now gets the file path through an env: variable (MATRIX_FILE) and runs rm -f "$MATRIX_FILE".
- cloudposse/github-action-jq@v0 is pinned to commit aff18a1f2e845b56fcfe995b01a558836dc2025b, with a # v0 comment.
- From the previous harden, I also fixed the escaped apostrophe (\u0027) in the description.
- I kept the jq script: block as upstream wrote it. It is a with: input, not a run: script.

One trade-off is not tested: the bash step now gets the whole matrix as an environment variable. A matrix larger than 128 KiB would hit Linux's size limit for one env variable and fail with "Argument list too long". Upstream's design avoided this, and the injection fix brings it back. Matrices of that size need a workaround, such as passing a file path as the matrix input.

