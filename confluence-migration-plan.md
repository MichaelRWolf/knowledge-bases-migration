# Confluence Migration Plan

**Account:** wolfenterprises.atlassian.net  
**Last Updated:** 2024-12-03

---

## Phase 1: Space Cleanup & Consolidation

### 1.1 Prune Dead Spaces

- [ ] Audit all spaces for activity
- [ ] Identify spaces with no recent updates (threshold: TBD)
- [ ] Archive or delete dead spaces
- [ ] Document pruned spaces and rationale

**Dead Spaces Identified:**

- (Add spaces here as identified)

### 1.2 Combine Related Spaces

- [ ] Identify related/overlapping spaces
- [ ] Plan consolidation strategy
- [ ] Execute space merges
- [ ] Verify merged content integrity

**Space Consolidation Options:**

#### Option A: Merge in Confluence (Not Recommended)

- Confluence does not support merging entire spaces
- Can move pages manually (Space Tools → Content Tools → Move)
- Limitations: breaks links, loses metadata, very time-consuming
- Not practical for large consolidations

#### Option B: Merge After Migration to Google Drive (Recommended) **SELECTED**

- Export both spaces separately as HTML
- Upload both to Google Drive (convert to Docs)
- Merge folders in Drive after conversion
- Preserves all content, easier than Confluence moves
- Can reorganize structure in Drive without breaking links
- **Post-processing step:** After migration, merge space folders in Drive and update "Merged to" column in migration grid

**Space Consolidation Plan:**

- (Add consolidation plans here)

---

## Phase 2: Space Migration Status

### Migration Status Legend

| Indicator | Description           |
|:----------|:----------------------|
| ____      | Not yet begun         |
| WIP       | Work In Progress      |
| DONE      | Completed             |
| -->       | Intentionally skipped |
| N/A       | Not Applicable        |

### One-Time Setup Steps

1. **Set up Google VM** - One-time setup for all spaces (see [vm-migration-runbook.md](vm-migration-runbook.md))

### Per-Space Migration Steps

1. **Export HTML** - Export Confluence space as HTML (always flat — hierarchy in `index.html` only)
2. **Upload to Drive** - Upload export folder to Google Drive with conversion enabled
   - Create destination folder in Drive
   - Enable "Convert uploaded files to Google Docs format" (in Drive settings)
   - Upload the entire export folder to the destination folder
   - Wait for conversion to complete (Drive converts `.html` files to Google Docs automatically)
3. **Verify Conversion** - Confirm all pages converted to Google Docs
   - Confirm all HTML pages have been converted to Google Docs
   - Spot-check a few documents to ensure content is readable
   - Verify the number of Google Docs matches the number of pages
4. **Optional: Reconstruct Hierarchy** - Parse `index.html` to rebuild tree structure (see [hierarchy-reconstruction.md](hierarchy-reconstruction.md))
5. **Post-Processing: Merged to** - If this space was merged into another space in Drive, record the parent space key (e.g., "LIV") or "N/A" if not merged

### Spaces Migration Grid

Confluence Export URLs

| Space Key  | Space Name                           | Confluence Export URL                                                        | Status |
|------------|--------------------------------------|------------------------------------------------------------------------------|--------|
| LIV        | Living                               | <https://wolfenterprises.atlassian.net/wiki/spaces/LIV/settings/export>      | D Z U  |
| ALIGN      | BLOOM                                | <https://wolfenterprises.atlassian.net/wiki/spaces/ALIGN/settings/export>    | D Z U  |
| FIN        | Finances                             | <https://wolfenterprises.atlassian.net/wiki/spaces/FIN/settings/export>      | D Z U  |
| IC         | Impact Circle                        | <https://wolfenterprises.atlassian.net/wiki/spaces/IC/settings/export>       | D Z U  |
| LnD        | Learning & Develoopment              | <https://wolfenterprises.atlassian.net/wiki/spaces/LnD/settings/export>      | D Z U  |
| MOM        | Mom                                  | <https://wolfenterprises.atlassian.net/wiki/spaces/MOM/settings/export>      | D Z U  |
| WE         | Wolf Enterprises                     | <https://wolfenterprises.atlassian.net/wiki/spaces/WE/settings/export>       | D Z U  |
|------------|--------------------------------------|------------------------------------------------------------------------------|--------|
| ~651898979 | Michael's Personal Space             |                                                                              |        |
|------------|--------------------------------------|------------------------------------------------------------------------------|--------|
| Projects   | BLOOM Projects                       | <https://wolfenterprises.atlassian.net/wiki/spaces/Projects/settings/export> | D Z U  |
| COAC       | Coaching                             | <https://wolfenterprises.atlassian.net/wiki/spaces/COAC/settings/export>     | D Z U  |
| FIEG       | Fidelity Investment & Eliassen Group | <https://wolfenterprises.atlassian.net/wiki/spaces/FIEG/settings/export>     | D Z U  |
| HR         | Hillrom                              | <https://wolfenterprises.atlassian.net/wiki/spaces/HR/settings/export>       | D Z U  |
| RAD        | Radtac                               | <https://wolfenterprises.atlassian.net/wiki/spaces/RAD/settings/export>      | D Z U  |
| SEP        | Software Engineer Program            | <https://wolfenterprises.atlassian.net/wiki/spaces/SEP/settings/export>      | D Z U  |
| DLC        | Soul Leadership                      | <https://wolfenterprises.atlassian.net/wiki/spaces/DLC/settings/export>      | - - -  |
|------------|--------------------------------------|------------------------------------------------------------------------------|--------|

Google Drive Imported URLs

| Space Key  | Space Name                           | Google Drive URL                                                           |
|------------|--------------------------------------|----------------------------------------------------------------------------|
| LIV        | Living                               | <https://drive.google.com/drive/folders/1MBx3Y0X2PxEd0gIMSXG2NtQoaNuvrMUK> |
| ALIGN      | BLOOM                                | <https://drive.google.com/drive/folders/1vfvcgNoLXta0i6LVgLl_ouJnhrsF6rQc> |
| FIN        | Finances                             | <https://drive.google.com/drive/folders/1ftip4KjBndhD1NksKfCT8xp7vSYF_99A> |
| IC         | Impact Circle                        | <https://drive.google.com/drive/folders/1_SJJoxxfxgn6HMkOIz110G9N3E_zXqnE> |
| LnD        | Learning & Develoopment              | <https://drive.google.com/drive/folders/1dtS5TLK-qUAN06qD86LTzJxjSKzXlkuC> |
| MOM        | Mom                                  | <https://drive.google.com/drive/folders/1v3f-9enJ8BkTqJkZdlqX-TVtEksQxtFq> |
| WE         | Wolf Enterprises                     | <https://drive.google.com/drive/folders/1R1N2kOw8c39BDqnFO2tENr62iynre7dH> |
|------------|--------------------------------------|----------------------------------------------------------------------------|
| ~651898979 | Michael's Personal Space             | <https://drive.google.com/drive/folders/1uIjsnLbUDhC6TbXvoI6O41mx-RFYM0bx> |
|------------|--------------------------------------|----------------------------------------------------------------------------|
| Projects   | BLOOM Projects                       | <https://drive.google.com/drive/folders/1yHpuT3_HtMJkEiOO6C9jDnE-WDOuInlR> |
| COAC       | Coaching                             | <https://drive.google.com/drive/folders/1e2E_S_369fqEFTiCeUr0-KNu3-wrHbfb> |
| FIEG       | Fidelity Investment & Eliassen Group | <https://drive.google.com/drive/folders/1Q6pokPI9x8WFdPoyNzmV3XNTQoSWZM-l> |
| HR         | Hillrom                              | <https://drive.google.com/drive/folders/1pU2ZjavcFPy6SJemjYD6IJCCeUr6dNQh> |
| RAD        | Radtac                               | <https://drive.google.com/drive/folders/1_o0otb3k9UuSKotJ9osrCghL4LbkZQJc> |
| SEP        | Software Engineer Program            | <https://drive.google.com/drive/folders/16WE1hUh0RZs3OEJ8f6i6Vq6UUjbcC-SR> |
| DLC        | Soul Leadership                      | Empty Space                                                                |
|------------|--------------------------------------|----------------------------------------------------------------------------|

### SPACES to Consolidate

Spaces found but not yet in migration grid (evaluate for consolidation or separate migration):

- **BLOOM Projects** - Consider consolidating with BLOOM
- **Coaching**
- **Fidelity Investment & Eliassen Group**
- **Hillrom**
- **Radtac**
- **Software Engineer Program**
- **Soul Leadership**

---

## Phase 3: Post-Migration Tasks

### Per-Space Post-Migration

- [ ] Verify document count matches page count
- [ ] Spot-check content quality
- [ ] Verify images/attachments preserved
- [ ] Test search functionality
- [ ] Create "How to find things" guide for users

### Global Post-Migration

- [ ] Build index of all migrated spaces
- [ ] Establish naming conventions
- [ ] Set up AI-first indexing (optional)
- [ ] Document migration lessons learned

---

## Notes

- **Set up Google VM** is a one-time task (done once, applies to all spaces)
- Update status by changing "Not Started" → "WIP" → "DONE"
- Add new spaces to the grid as discovered
- Document any issues or special handling in Notes column
- See [pipelines/confluence-pipeline.md](pipelines/confluence-pipeline.md) for detailed step instructions
