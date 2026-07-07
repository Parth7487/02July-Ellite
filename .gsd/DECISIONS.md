# Decisions

This file will store all Architectural Decision Records (ADRs) for the Elite Ti theme development.

## ADR-01: Native Liquid & Alpine.js for Stateful Controls
- **Status**: Accepted
- **Context**: Shopify store needs dynamic JDM configurators without sacrificing page load speeds.
- **Decision**: Reject React integration. Use custom Liquid schemas paired with Alpine.js for lightweight reactivity and state coordination.

## ADR-02: Target Shopifydevstudio Theme Only
- **Status**: Accepted
- **Context**: Avoid synchronizing edits across multiple themes which leads to potential merge conflicts or configuration mismatches.
- **Decision**: All local changes and pushes should target the draft theme `Shopifydevstudio` (ID: `189773447449`) exclusively. Pushing to secondary or sibling themes is discontinued.
