<!-- markdownlint-disable -->

# Hardening Report: cloudposse--github-action-matrix-extended/0.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cloudposse--github-action-matrix-extended/0.2.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml composite step references an action by a mutable tag instead of a full 40-character commit SHA: `uses: cloudposse/github-action-jq@v0`.

Locations:

- `action.yml:31`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 94a4789..f33824e 100644
--- a/action.yml
+++ b/action.yml
@@ -27,56 +27,26 @@ outputs:
 runs:
   using: "composite"
   steps:
     - id: matrix
       uses: cloudposse/github-action-jq@v0
       with:
         compact: true
         input: ${{ inputs.matrix }}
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
+        script: "def name: ${{ inputs.sort-by }};\ndef group: ${{ inputs.group-by }};\n\ndef nestedMatricesLevelsAre(v): ${{ inputs.nested-matrices-count }} == v; \n\ndef chunk: .key / 256 | floor;\ndef groupName: [(.value | group), (chunk | if . == 0 then empty else . end)] | join(\" \");\ndef groupRange: [first, last] | map(.value | name) | join(\" - \");\n\ndef toGHAMatrix: {\"include\": . } ;\n\ndef oneLevelMatrix: . ;\n\ndef twoLevelMatrix: \n    group_by(group) |\n    map( to_entries | group_by(chunk) | \n        map({\n            \"name\": first | groupName,\n            \"items\": map(.value) | toGHAMatrix | tostring\n        })\n    ) | flatten;\n\ndef threeLevelMatrix:\n    group_by(group) |\n    map({\n      \"name\": first | group,\n      \"items\": ( to_entries | group_by(chunk) | \n        map({\n          \"name\": groupRange,\n          \"items\": map(.value) | toGHAMatrix | tostring\n        }) | toGHAMatrix | tostring\n      )\n    });\n\ndef groupingStrategy:\n    if nestedMatricesLevelsAre(3) then \n        threeLevelMatrix\n    elif nestedMatricesLevelsAre(2)  then \n        twoLevelMatrix \n    else \n        oneLevelMatrix \n    end; \n\ndef parseInput:\n    if type == \"array\" then . else .include end;\n\nparseInput | sort_by(name) | groupingStrategy | toGHAMatrix\n"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

I pinned cloudposse/github-action-jq@v0 to its full commit SHA, aff18a1f2e845b56fcfe995b01a558836dc2025b, with a '# v0' comment. The earlier harden's patch only rewrote the jq script from a YAML block scalar into one double-quoted string. The script is the same either way and nothing security-related changed, so I left the readable block form as upstream wrote it. The inputs (sort-by, group-by, nested-matrices-count) are still placed directly into the jq script. That is upstream's design, and the script is passed to the action as input, not run by a shell.

