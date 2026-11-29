<!--
SPDX-License-Identifier: Apache-2.0
Copyright 2026 Andexor Network, Inc.
Author: Ed Jenkins
-->

# Feature Specification: An index on the key of a fact

**Feature Branch**: `91-fact-key-index`

**Created**: 2026-11-29

**Status**: Implemented. The migration is applied to the preview and the production database.

**Input**: Issue #91. The fourth audit of `andexor-carmen-api`, of 2026-11-29, found that the list of fact names for auto-complete reads every stored fact on each call, because the only index on `enrichment_fact` starts with `company_id`.

## User Scenarios and Testing

### User Story 1 - The suggestions for fact names stay quick (Priority: P3)

**Independent Test**: On SQLite with 150,000 facts, the names are listed in 0.2 ms through the index, against 56 ms without it.

**Acceptance Scenarios**:

1. **Given** many stored facts,\
   **When** `andexor-carmen-api` lists the fact names in use,\
   **Then** it reads one row of the index for each distinct name, not every fact.

## Requirements

- **FR-001**: The migration `0031_fact_key_index` adds the index `enrichment_key_idx` on `enrichment_fact(key)`.
- **FR-002**: No table, column, or stored value changes.
- **FR-003**: `andexor-carmen-api` changes its query to step through the index from one name to the next; that change follows this one, in that repo.
- **FR-004**: The migration is applied to the preview database first and then to the production database.

## Success Criteria

- **SC-001**: `./tools/build_schema.sh && python3 tools/check_schemas.py` prints ALL PASS.
- **SC-002**: Both databases are at schema version 31 and hold the index. Checked on 2026-11-29.
