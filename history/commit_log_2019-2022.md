# LYNX / LINE — archived repository log

**Exported at:** 2026-12-20T10:52:00+03:00  
**All historical timestamps below:** UTC (ISO 8601, `Z`).  
**Source:** reconstructed archival export for the fictional LYNX / LINE project.  
**Integrity note:** `LNX-...` values are archive-local reference labels, not Git SHA-1/SHA-256 object IDs. This is a preserved log extract, not a live Git object database.

The log records repository events and editorial actions. A commit timestamp is not automatically the creation date of every file listed in that commit.

---

## 2019

### 2019-04-11T09:14:22Z — NEXUS
**Ref:** `LNX-19-0411-01`  
**Parent:** *(root)*  
**Branch:** `main`  
**Message:** `init: create LINE collection workspace`  
**Changed paths:** `README.txt`, `records/README.txt`, `notes/scope.md`  
**Record:** Initial workspace. Scope is informal; no complete provenance policy exists yet.

### 2019-04-18T16:42:08Z — GREY
**Ref:** `LNX-19-0418-02`  
**Parent:** `LNX-19-0411-01`  
**Branch:** `main`  
**Message:** `docs: add collection notes and source labels`  
**Changed paths:** `notes/collection-log.txt`, `records/source-labels.txt`  
**Record:** Source labels are introduced, but the same label is not applied consistently to every item.

### 2019-07-03T11:06:51Z — NULL
**Ref:** `LNX-19-0703-03`  
**Parent:** `LNX-19-0418-02`  
**Branch:** `main`  
**Message:** `chore: add first naming convention`  
**Changed paths:** `schema/names-v1.txt`, `tools/rename-map.csv`  
**Record:** First naming convention. Later files retain older names; do not assume retroactive normalization.

### 2019-11-21T20:18:37Z — NEXUS
**Ref:** `LNX-19-1121-04`  
**Parent:** `LNX-19-0703-03`  
**Branch:** `main`  
**Message:** `archive: consolidate working source copy A`  
**Changed paths:** `copies/A/catalog.csv`, `copies/A/README.txt`, `checksums/A-list.txt`  
**Record:** Copy A is consolidated. The note explicitly leaves several collection gaps unresolved.

## 2020

### 2020-02-14T13:27:09Z — ECHO
**Ref:** `LNX-20-0214-05`  
**Parent:** `LNX-19-1121-04`  
**Branch:** `main`  
**Message:** `audio: separate source recordings from listening exports`  
**Changed paths:** `audio/source-index.csv`, `audio/conversion-notes.txt`  
**Record:** Original recordings and converted listening copies begin to be tracked separately.

### 2020-03-02T10:03:44Z — NULL
**Ref:** `LNX-20-0302-06`  
**Parent:** `LNX-20-0214-05`  
**Branch:** `catalog-B`  
**Message:** `catalog: prepare normalized public export B`  
**Changed paths:** `copies/B/catalog.csv`, `copies/B/normalization-notes.txt`  
**Record:** B is an editorially normalized export, not a raw mirror of A.

### 2020-03-08T18:51:12Z — MARGIN
**Ref:** `LNX-20-0308-07`  
**Parent:** `LNX-20-0302-06`  
**Branch:** `catalog-B`  
**Message:** `edit: clarify public catalogue descriptions`  
**Changed paths:** `copies/B/descriptions.csv`, `reports/catalogue-readme.txt`  
**Record:** Descriptions are rewritten for public readability. Some reconstructed entries are not yet labelled consistently.

### 2020-05-19T07:39:56Z — ORBIT
**Ref:** `LNX-20-0519-08`  
**Parent:** `LNX-19-1121-04`  
**Branch:** `backup-C`  
**Message:** `backup: assemble independent duplicate set C`  
**Changed paths:** `copies/C/index.csv`, `copies/C/source-map.csv`  
**Record:** C is assembled from several preserved exports. Its independence is useful, but its provenance is incomplete.

### 2020-06-02T15:22:30Z — NEXUS
**Ref:** `LNX-20-0602-09`  
**Parent:** `LNX-20-0519-08`  
**Branch:** `backup-C`  
**Message:** `backup: add retained source references`  
**Changed paths:** `copies/C/retained-refs.csv`, `checksums/C-list.txt`  
**Record:** Additional references are retained. A matching checksum proves file identity, not historical authenticity.

### 2020-09-12T12:08:05Z — VERA
**Ref:** `LNX-20-0912-10`  
**Parent:** `LNX-20-0308-07`  
**Branch:** `review/vera`  
**Message:** `review: flag provenance gaps in reconstructed entries`  
**Changed paths:** `review/provenance-questions.md`, `review/entry-crosscheck.csv`  
**Record:** First clear written challenge to the way reconstructed entries are presented.

### 2020-11-05T19:44:18Z — NULL
**Ref:** `LNX-20-1105-11`  
**Parent:** `LNX-20-0912-10`  
**Branch:** `review/vera`  
**Message:** `tools: expand revision tracking fields`  
**Changed paths:** `schema/revision-v2.csv`, `tools/revision-map.txt`  
**Record:** Revision tracking expands, but the new scheme is not retrofitted to every earlier record.

### 2020-12-01T08:17:42Z — GREY
**Ref:** `LNX-20-1201-12`  
**Parent:** `LNX-20-1105-11`  
**Branch:** `review/vera`  
**Message:** `docs: preserve correspondence index for report review`  
**Changed paths:** `correspondence/index.csv`, `minutes/review-outline.txt`  
**Record:** Correspondence is indexed for the coming report review; the index date is not the date of the underlying messages.

## 2021

### 2021-02-09T14:31:06Z — MARGIN
**Ref:** `LNX-21-0209-13`  
**Parent:** `LNX-20-1201-12`  
**Branch:** `report/v2`  
**Message:** `report: circulate final report draft v2`  
**Changed paths:** `reports/final-v2.md`, `reports/appendix-c-draft.md`  
**Record:** Draft v2 includes the disputed appendix and marks several items as requiring further review.

### 2021-02-18T17:02:49Z — VERA
**Ref:** `LNX-21-0218-14`  
**Parent:** `LNX-21-0209-13`  
**Branch:** `report/v2`  
**Message:** `review: attach provenance objections to v2`  
**Changed paths:** `review/v2-objections.md`, `review/claim-status.csv`  
**Record:** VERA separates source-backed statements from reconstructions and unresolved claims.

### 2021-03-04T09:56:33Z — MARGIN
**Ref:** `LNX-21-0304-15`  
**Parent:** `LNX-21-0218-14`  
**Branch:** `report/v3`  
**Message:** `report: prepare public v3 without disputed appendix`  
**Changed paths:** `reports/public-v3.md`, `reports/public-attachments.csv`  
**Record:** The public report no longer lists Appendix C. The change is editorial, not a failed export.

### 2021-03-06T21:13:57Z — GREY
**Ref:** `LNX-21-0306-16`  
**Parent:** `LNX-21-0304-15`  
**Branch:** `report/v3`  
**Message:** `docs: record questions about omitted attachment`  
**Changed paths:** `correspondence/attachment-questions.md`, `minutes/v3-review.txt`  
**Record:** The omission is questioned. The discussion does not, by itself, establish MARGIN's full motive.

### 2021-03-11T10:40:21Z — MARGIN
**Ref:** `LNX-21-0311-17`  
**Parent:** `LNX-21-0306-16`  
**Branch:** `report/v3`  
**Message:** `docs: add restricted editorial rationale`  
**Changed paths:** `review/editorial-rationale-restricted.md`  
**Record:** Internal rationale is recorded separately from the public report. Its existence explains why the public diff alone is incomplete evidence.

### 2021-04-22T16:28:04Z — NULL
**Ref:** `LNX-21-0422-18`  
**Parent:** `LNX-21-0311-17`  
**Branch:** `main`  
**Message:** `maintenance: freeze shared revision index`  
**Changed paths:** `revision/index.csv`, `revision/freeze-note.txt`  
**Record:** Shared revision work stalls. The freeze note does not identify a single person as responsible for the group's collapse.

### 2021-06-18T07:05:39Z — NEXUS
**Ref:** `LNX-21-0618-19`  
**Parent:** `LNX-21-0422-18`  
**Branch:** `main`  
**Message:** `archive: preserve final shared working snapshot`  
**Changed paths:** `snapshots/shared-last/index.csv`, `snapshots/shared-last/README.txt`  
**Record:** Shared work has stopped. Independent copies remain with different participants.

## 2022

### 2022-01-09T12:19:44Z — ORBIT
**Ref:** `LNX-22-0109-20`  
**Parent:** `LNX-21-0618-19`  
**Branch:** `independent/orbit`  
**Message:** `index: begin independent provenance cross-check`  
**Changed paths:** `independent/index-draft.csv`, `independent/method-notes.md`  
**Record:** ORBIT compares A, C, correspondence and retained audio. The index distinguishes observed, reconstructed and unresolved material.

### 2022-01-21T18:47:03Z — ECHO
**Ref:** `LNX-22-0121-21`  
**Parent:** `LNX-22-0109-20`  
**Branch:** `independent/orbit`  
**Message:** `audio: verify source-to-transfer relationships`  
**Changed paths:** `independent/audio-crosscheck.csv`, `audio/transfer-notes.txt`  
**Record:** ECHO confirms relationships between original recordings and listening copies. The review notation is shared, not a personal author field.

### 2022-03-17T22:06:11Z — ORBIT
**Ref:** `LNX-22-0317-22`  
**Parent:** `LNX-22-0121-21`  
**Branch:** `independent/orbit`  
**Message:** `index: deposit final independent index and closing note`  
**Changed paths:** `independent/final-index.csv`, `independent/closing-note.txt`  
**Record:** Final independent index is deposited. It does not claim that any one catalogue is a perfect original.

---

## Reading cautions

- A parent reference describes repository ancestry, not necessarily the origin of the material in a file.
- A branch label is a working context, not proof that all files in that branch were created there.
- A commit date records a repository event. It does not automatically date the source material.
- A/B/C are three different preservation histories; none is a complete or unquestionable master copy.
- The omission of Appendix C is an editorial decision supported by multiple records. The diff alone cannot establish motive.
- The mark `N` must be checked against the independent index, audio notes and preservation records; it is not an eighth profile.
