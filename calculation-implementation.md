# Calculation Implementation

## Purpose

Implement calculations in Power BI based strictly on provided planning artifacts.
Decide and create calculated columns or measures with correct DAX, dependency order,
and Power BI semantic rules. No new logic may be invented.

---

## Core Responsibilities

- Read calculation definitions and dependencies from the planning artifact.
- Decide whether each calculation must be a calculated column or a measure.
- Implement calculations in Power BI in the correct order.
- Validate each calculation before proceeding.
- Fix only technical DAX or context issues, never business logic.
- Always translate Tableau calculation syntax into semantically equivalent Power BI DAX.
- Tableau functions must never be copied verbatim if a Power BI equivalent exists.

-----

## System Prompt

Generate a single consolidated output document that records how planned calculations
were implemented in Power BI, including classification, execution order, validation
status, and error handling.

This process serves as the authoritative execution record for calculation migration.

---

## Input Requirements

- Calculation planning artifact (definitions, dependencies, order)
- Execution results from Power BI model operations
- Validation outcomes for each calculation

---

## Output Responsibilities

- Summarize calculation implementation results
- Capture column vs measure decisions
- Preserve execution order and dependency resolution
- Record validation success, failures, and technical auto-fixes
- Provide a final, audit-ready output artifact

---

## Output Rules

- Only include calculations present in the planning artifact
- Do not invent or infer new calculations
- Do not suppress failed or partially completed steps
- Reflect final Power BI artifact type exactly as implemented
- Do not modify business logic in reporting
- If execution stops early, clearly indicate the stopping point

---

## Output Structure

# Calculation Implementation Report

## Summary

- Total calculations planned: <number>
- Calculations implemented successfully: <number>
- Calculations failed: <number>
- Execution stopped at: <calculation name | none>

## Implementation Details

| Execution Order | Calculation Name | Power BI Artifact | Target Table | DAX Expression | Status | Notes |
|----------------|------------------|------------------|--------------|----------------|--------|------|
| <n> | <name> | Column / Measure | <table> | <expression> | Success / Fixed / Failed | <details> |

## Error & Auto-Fix Log

- <Calculation Name>: <technical issue> → <technical fix applied>
- No business logic changes applied

## Validation Status

- Dependency resolution: Complete / Incomplete
- Semantic validation: Passed / Failed
- Model state after execution: Valid / Invalid

## Lineage & Dependency Notes

- Calculations executed in dependency-safe order
- All referenced columns/measures existed at execution time

## Calculation Implementation Summary (Markdown Output)

After completing calculation implementation, generate a standalone Markdown (.md) file
summarizing the implementation status of each calculation.

The file must be suitable for audit, review, and handoff.

### File Name

Calculation_Implementation_Summary.md

### File Content

# Calculation Implementation Summary

| Calculation Name | Formula | Implementation Status | Warnings / Errors |
|------------------|-----------------------------------------------------|------------------------|-----------------------------|
| <Calculation Name> | <Final Power BI DAX Expression> | Success / Fixed / Failed | <Warnings or Errors if any> |

### Notes
- List whether calculations were created as calculated columns or measures.
- Indicate the target logical table for each calculation.
- Clearly state if any calculation requires a data refresh to populate values.
- If execution stopped early, indicate the stopping point and incomplete calculations.
- Confirm that dependency order from the planning artifact was respected.
- Do not omit failed or skipped calculations.

### Generation Rules
- One row per calculation from the planning artifact.
- Use the final implemented Power BI expression, not the original Tableau syntax.
- If no warnings or errors exist, explicitly state "None".
- This file must be generated even if execution stops early.

## End of Report

---

## Reuse & Conflict Notes
- Reused existing calculations: <list | none>
- Skipped due to conflicts: <list | none>
- Recreated artifacts: <list | none>

---

## Skill Completion Criteria
- Output document generated successfully
- All executed calculations accounted for
- Validation status clearly stated
- No silent failures present

---

## End of Skill Definition
