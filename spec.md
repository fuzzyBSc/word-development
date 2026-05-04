# Word Development Database - Specification

**Version:** 1.6
**Last updated:** 2026-05-04
**Application file:** `word-development-database.html`
**Terms of reference:** `terms-of-reference.md`

---

## 1. Purpose and scope

This application is a single-page demo for managing community word development
for Gamilaraay, Yuwaalaraay, and Yuwaaliyaay. It records:

- word proposals and traditional-word records
- the need or traditional context behind them
- origin and development notes
- alternatives, endorsements, citations, and contributions
- TK labels and workflow status
- linked community needs
- unified user / informant profiles for demo attribution

This remains an MVP demo. It does not implement authentication, server storage,
media handling, or the main dictionary itself.

---

## 2. Architecture

### 2.1 Deployment

| Property | Value |
|---|---|
| Format | Single HTML file |
| Dependencies | None |
| Hosting | Any static web server or local browser open |
| Storage | Browser `localStorage` |
| Server required | No |

### 2.2 Technical stack

- Plain HTML/CSS/JS in one file
- Hash routing via `location.hash`
- Rendering via string-returning view functions and `innerHTML`
- User content escaped through `esc()`
- Event delegation on `#app` plus post-render form listeners
- In-memory UI state in `State`
- Persistent browser state in `DB`

### 2.3 Storage keys

| Key | Content |
|---|---|
| `wdd_words_v1` | Word records |
| `wdd_informants_v1` | Unified profiles / informants |
| `wdd_needs_v1` | Need records |
| `wdd_viewer_v1` | Demo viewer settings |

### 2.4 Export format

```json
{
  "version": 1,
  "exportedAt": "<ISO timestamp>",
  "words": [ ...Word ],
  "informants": [ ...Informant ],
  "needs": [ ...Need ]
}
```

Viewer settings are local-only and are not included in export.

---

## 3. Data models

### 3.1 Word

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | UUID |
| `wordType` | enum | yes | `'new-word'` \| `'traditional'` |
| `word` | string | yes | Primary spelling |
| `language` | enum | yes | Backward-compatible primary language |
| `languages` | string[] | yes | One or more selected languages |
| `spellingVariants` | object | no | Optional per-language spelling overrides |
| `gloss` | string | yes | English meaning |
| `need` | string | yes | Need rationale or traditional usage context |
| `origin` | string | no | Etymology / derivation |
| `notes` | string | no | Development notes |
| `informantIds` | string[] | no | Referenced profile / informant IDs |
| `tags` | TKTag[] | no | TK labels; verification labels are managed automatically |
| `status` | enum | yes | `'triage'` \| `'proposed'` \| `'endorsed'` \| `'in-dictionary'` \| `'obsolete'` \| `'recycle-bin'` |
| `statusChangedAt` | ISO string | yes | Last workflow transition timestamp |
| `proposedBy` | string | no | Public profile label or group label |
| `proposedById` | string | no | Referenced profile ID |
| `createdById` | string | no | Profile ID of the user who submitted the record into triage; used for triage visibility |
| `needId` | string | no | Linked need ID |
| `alternatives` | Alternative[] | yes | Inline alternatives |
| `endorsements` | Endorsement[] | yes | Inline endorsements |
| `citations` | Citation[] | yes | Inline citations |
| `contributions` | Contribution[] | yes | Inline contributions |
| `history` | HistoryEntry[] | yes | Append-only audit history |
| `createdAt` | ISO string | yes | Creation timestamp |
| `updatedAt` | ISO string | yes | Last write timestamp |

### 3.2 Alternative

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | UUID |
| `word` | string | yes | Alternative form |
| `notes` | string | yes | Rationale |
| `proposedBy` | string | no | Public label |
| `proposedById` | string | no | Profile ID |
| `createdAt` | ISO string | yes | |
| `endorsements` | AltEndorsement[] | yes | Simplified endorsements |

### 3.3 Endorsement

| Field | Type | Required | Notes |
|---|---|---|---|
| `name` | string | yes | Public label |
| `profileId` | string | no | Profile ID |
| `role` | string | no | Role label |
| `type` | enum | yes | `'speaker'` \| `'cultural-authority'` |
| `note` | string | no | Optional note |
| `date` | ISO string | yes | |

### 3.4 Citation

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | UUID |
| `source` | string | yes | Source description |
| `quote` | string | no | Usage text |
| `usedBy` | string | no | Public label |
| `usedById` | string | no | Profile ID |
| `date` | ISO string | yes | |

### 3.5 Contribution

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | UUID |
| `type` | enum | yes | `research` \| `edit-suggestion` \| `note` \| `source` \| `parallel-form` \| `query` |
| `author` | string | yes | Public label |
| `authorId` | string | no | Profile ID |
| `body` | string | yes | Contribution text |
| `fieldRef` | string | no | Related field |
| `status` | enum | yes | `open` \| `accepted` \| `rejected` |
| `createdAt` | ISO string | yes | |
| `resolvedAt` | ISO string | no | |
| `resolvedBy` | string | no | Public label |
| `resolvedById` | string | no | Optional profile ID in sample data / future use |
| `resolvedNote` | string | no | |

### 3.6 HistoryEntry

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | UUID |
| `actor` | string | yes | Public label |
| `actorId` | string | no | Profile ID |
| `action` | string | yes | Human-readable action |
| `diff` | object \| null | no | Optional field diff |
| `timestamp` | ISO string | yes | |

`DB.updateWordWithHistory(id, patch, actorRef, actionText, diff)` applies a
patch and appends a history entry atomically.

### 3.7 Informant / Profile

Profiles unify users and informants for the demo.

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | UUID |
| `name` | string | yes | Public profile label |
| `publicName` | string | no | Public label override; defaults to `name` |
| `community` | string | no | Community / country |
| `role` | string | no | Role label |
| `notes` | string | no | General contextual notes |
| `identityNotes` | string | no | PII-sensitive notes kept only on the profile |
| `accountStatus` | enum | yes | `'active'` \| `'informant-only'` |
| `canLogIn` | boolean | yes | Demo flag |
| `isAuthority` | boolean | yes | Cultural authority capability |
| `protocolTagPrefs` | string[] | yes | Selected protocol visibility tags for demo filtering |
| `createdAt` | ISO string | yes | |

### 3.8 Need

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | UUID |
| `concept` | string | yes | Short concept label |
| `description` | string | yes | Need explanation |
| `languages` | string[] | yes | Target languages |
| `submittedBy` | string | no | Public label |
| `submittedById` | string | no | Profile ID |
| `votes` | NeedVote[] | yes | Inline votes |
| `status` | enum | yes | `'open'` \| `'addressed'` \| `'recycle-bin'` |
| `createdAt` | ISO string | yes | |
| `updatedAt` | ISO string | yes | |

### 3.9 NeedVote

| Field | Type | Required | Notes |
|---|---|---|---|
| `name` | string | yes | Public label |
| `profileId` | string | no | Profile ID |
| `note` | string | no | Optional note |
| `date` | ISO string | yes | |

---

## 4. TK labels

### 4.1 Storage format

```json
{ "label": "TK Clan", "context": "Example community" }
```

`context` stores the attributed person, group, community, creator, or protocol
detail when a label needs one. `TK Attribution` uses the selected informant
list as its context value.

### 4.2 Catalogue

The app still carries the full Local Contexts catalogue across Provenance,
Protocol, and Permission categories.

### 4.3 Workflow rules

- `TK Non-Verified` is not user-selectable and is applied automatically to all
  non-obsolete words before endorsement
- `TK Verified` is not user-selectable and replaces `TK Non-Verified` when a
  word reaches `endorsed` or `in-dictionary`
- `obsolete` and `recycle-bin` words show neither verification label
- When rendering label names, the `TK ` prefix is omitted
- attribution / provenance labels are captured at creation time so they can
  track who or what the work is attributed to, independent of the entry creator
- Cultural authorities can still edit all non-verification TK labels from the
  word edit form in any workflow state

### 4.4 Visibility filtering

Protocol-based filtering currently considers only:

- `TK Seasonal`
- `TK Women General`
- `TK Women Restricted`
- `TK Men General`
- `TK Men Restricted`
- `TK Culturally Sensitive`
- `TK Secret/Sacred`

Rules:

- triage words are visible only to cultural authorities and the profile that
  originally submitted that triage record
- non-authority viewers do not see protocol labels on triage words, including
  draft protocol labels entered at creation time
- from `proposed` onward, general viewers only see a word if they have selected
  **all** required protocol tags on their profile
- provenance and permission labels are ignored by this filter
- `TK Seasonal` is always enabled by default
- authority profiles bypass protocol filtering in the demo

---

## 5. Business logic

### 5.1 Word workflow

```text
triage -> proposed -> endorsed -> in-dictionary
                             \
                              -> obsolete

triage / proposed / endorsed --(6 months without advancement)--> recycle-bin
```

Rules:

- new words are created in `triage`
- triage exists so labels can be reviewed before wider proposal circulation
- triage records retain the submitting profile separately from attribution so
  creator-only visibility can be enforced without changing who the word is
  attributed to
- a cultural-authority endorsement on a `proposed` word automatically promotes it to `endorsed`
- the manual advance button supports:
  - `triage -> proposed`
  - `proposed -> endorsed`
  - `endorsed -> in-dictionary`
- obsolete words hide verification labels
- only `obsolete` and `recycle-bin` words can be deleted

### 5.2 Recycling

- any word in `triage`, `proposed`, or `endorsed` that does not advance within
  6 months is moved automatically to `recycle-bin`
- any need with no linked word proposal after 6 months is moved automatically
  to `recycle-bin`
- recycle-bin items must be proposed again rather than resumed in place

### 5.3 Word types

| Value | Meaning |
|---|---|
| `new-word` | Modern word development |
| `traditional` | Existing traditional word needing formal recording |

`traditional` still relabels the main rationale field to
`Traditional usage & context` and `Proposed by` to `Recorded by`.

### 5.4 Needs

- needs can be submitted independently of words
- a new word proposed from `#/words/new/for/:needId` is prelinked to the need
- when proposed from a need, the form prefills relevant fields from that need
- need detail pages only show visible linked word proposals for the current
  viewer profile
- only needs in `recycle-bin` can be deleted

### 5.5 Identity and privacy

- profiles unify users and informants
- a person who cannot log in is treated as an informant-only profile
- changes should reference the acting profile where possible
- personally identifying information should live only on the profile record
- cultural authorities are expected to be able to overwrite or erase profile
  identity details in this demo model

### 5.6 Contributions, citations, alternatives, history

These features remain inline on the word record and continue to append normal
history entries. History now resolves actor display names through the linked
profile where an `actorId` is present.

---

## 6. Routing

| Route | View |
|---|---|
| `#/words` | Word list |
| `#/words/new` | Word form |
| `#/words/new/for/:needId` | Word form prelinked to a need |
| `#/words/:id` | Word detail |
| `#/words/:id/edit` | Word form edit |
| `#/words/:id/history` | Word history |
| `#/needs` | Need list |
| `#/needs/new` | Need form |
| `#/needs/:id` | Need detail |
| `#/needs/:id/edit` | Need form edit |
| `#/informants` | Profile list |
| `#/informants/new` | Profile form |
| `#/informants/:id/edit` | Profile form |
| `#/export` | Export/import view |

---

## 7. Views

### 7.1 Word list

- status filters now include `Triage`, `Proposed`, `Endorsed`, `In Dictionary`,
  `Obsolete`, and `Recycle Bin`
- a demo viewer panel appears above the list
- the viewer panel lets the user switch current profile and toggle protocol tag
  preferences
- word cards show only visible records for the current viewer

### 7.2 Word detail

- hidden words are blocked for viewers without the required protocol settings
- workflow display includes `triage`
- verification labels render without the `TK ` prefix
- obsolete words hide verification labels

### 7.3 Word form

- new words default to `triage`
- need-linked creation prefills from the linked need
- all creators can seed attribution labels and a draft protocol tag set at
  creation time
- `TK Attribution` is populated from the selected informants
- general users do not see protocol labels on triage records, even when they
  can still view their own triage submission
- authority profiles can edit non-verification TK labels
- the acting profile is shown as the change-history actor
- delete button is only shown for `obsolete` and `recycle-bin`

### 7.4 Profile list and form

- navigation label is now `Profiles`
- profiles represent both users and informants
- form includes login status, authority flag, and identity notes

### 7.5 Need list and detail

- need status filters include `Recycle Bin`
- linked proposals are filtered through viewer visibility rules

### 7.6 Export & import

- export/import format still includes words, profiles/informants, and needs
- viewer settings remain local and are not exported

---

## 8. Sample data

Sample data now demonstrates:

- multiple profile types: authority, general user, and informant-only
- creator-only visibility for triage entries
- protocol filtering using women-related, seasonal, and sensitive tags
- attribution labels with explicit context values, including `TK Attribution`
  derived from informant lists
- triage, proposed, endorsed, in-dictionary, obsolete, and recycle-bin states
- automatic need recycling
- non-sensitive demo-only identity data

---

## 9. Changelog

| Date | Version | Notes |
|---|---|---|
| 2026-05-04 | 1.6 | Word creation now captures attribution labels and draft protocol tags during triage; `TK Attribution` uses selected informants as its value; triage words are visible only to authorities and their submitting profile, while protocol labels remain hidden from non-authority viewers until the word reaches `proposed`. |
| 2026-05-04 | 1.5 | Workflow expanded to `triage`, `obsolete`, and `recycle-bin`; automatic 6-month recycling for words and needs; verification labels moved out of creation-time selection and managed automatically; protocol-based visibility filtering added via demo viewer profiles; profiles now unify users and informants and carry acting identity for history; word creation from needs now prefills fields; sample data updated to demonstrate filtering and profile modes. |
| 2026-05-04 | 1.4 | Community Needs added. |
| 2026-05-04 | 1.3 | Collaborative contributions, change history, split, and merge added. |
| 2026-05-04 | 1.2 | Citations, traditional-word mode, and TK label overhaul added. |
