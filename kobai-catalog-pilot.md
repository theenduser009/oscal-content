# OSCAL Catalog connectivity pilot

I’d like to start with one Catalog example so we can test the full path together. All example titles, identifiers, and relationships below are fictional. The question I’d like us to answer is **“Which control does the Account Review subsection reference?”**

## Proposed domain and concepts

For this pilot, I’m proposing **Catalog** as the domain and **Publication**, **Catalog Group**, and **Control** as the three concepts. I’d keep **Catalog Group** as one class. A topic, section, and subsection are all groups. We can tell which level a group occupies by following its parent relationship.

## How the Catalog DIM stores the example

On our Snowflake side, the mapper takes one Archer publication and writes several rows to `DIM_OSCAL_CATALOG_ELEMENT`. Each row represents one element and has its own key. I’d read `ELEMENT_TYPE` first because it tells us what the keys inside that row’s `METADATA_JSON` mean. Here’s how the same publication appears across six rows. The JSON shows the fields used in this test.

| `ELEMENT_TYPE` | Proposed concept | What this row represents | Sample `METADATA_JSON` |
|---|---|---|---|
| `catalog` | Publication | The publication root | `{"uuid":"00000000-0000-4000-8000-000000000001"}` |
| `metadata` | Publication | The title and version of that same publication | `{"title":"Example Catalog","version":"1.0"}` |
| `groups` | Catalog Group | Topic | `{"id":"g-topics-101","title":"Requirements"}` |
| `groups` | Catalog Group | Section | `{"id":"g-sections-102","title":"Access Control"}` |
| `groups` | Catalog Group | Subsection with a control reference | `{"id":"g-subsections-103","title":"Account Review","links":[{"rel":"related","href":"#EX-AC-01"}]}` |
| `controls` | Control | Control ID, title, and original Archer record ID | `{"id":"EX-AC-01","title":"Review Accounts","props":[{"name":"archer-content-id","value":"104"}]}` |

## Two relationships to test

1. **Contains.** Each `CONTAINS` row in `FACT_OSCAL_CATALOG_DEPENDENCY` connects a parent DIM key (`FK_SOURCE_ELEMENT_HASH`) to a child DIM key (`FK_TARGET_ELEMENT_HASH`). Both endpoints join to `PK_DIM_OSCAL_CATALOG_ELEMENT_HASH` in DIM. The root contains the metadata row that supplies the publication title. Following the group relationships gives us **Example Catalog → Requirements → Access Control → Account Review**. A separate containment row connects the Catalog root to the control it owns.
2. **Links to a control.** On the *Account Review* subsection, the `related` link has an `href` of `#EX-AC-01`. The part after `#` matches the control’s `id` in this Catalog. On that control, the `props[]` entry named `archer-content-id` gives us the original Archer record ID.

## Expected result

For the test, please show the path from **Example Catalog** to **Account Review**, then follow its related link. The expected result is **Review Accounts**, control ID **EX-AC-01**, Archer record ID **104**. This checks the FACT relationships and the JSON field extraction in one walkthrough.
