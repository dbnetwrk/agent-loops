# Loop 1 — Audit where everything lives, then consolidate it into one home

Run this FIRST and alone. This is not a coding task — it's an operations audit.

The business runs on documents: SOPs, supplier and fulfilment paperwork, recipes
and formulations, customer service, creative, spreadsheets, the funnel. Right now
that material is spread across Drive, email, Slack, laptops and people's heads,
which means neither you nor an agent can reliably find the current version of
anything. This loop finds all of it, designs one home, moves it there, and leaves
rules so it stays that way.

Stay on Google Drive — it is already where most of this lives, and moving a
document business onto new infrastructure is a migration you do not need. The
work is making Drive *organised and machine-readable*, plus a small git repo
beside it for the text that benefits from version history.

```
[ Scope: Audit every place this business keeps information, then consolidate it
into ONE structured, agent-accessible home in Google Drive with a small git repo
alongside for versioned text. NOTHING IS DELETED, EVER — originals are archived,
not removed. Nothing is moved at all until I approve the proposed structure. This
is an operations and documentation task, not a software task.

ORIENT FIRST — inventory and interview before proposing anything. Ask in SMALL
BATCHES, five questions at a time, and write answers down as they arrive:
- Where does business material live today? Walk every candidate with me: Google
  Drive, Gmail attachments, Slack/WhatsApp threads, Notion, Dropbox, laptops and
  phones, the store admin, the 3PL or fulfilment portal, accounting, design tools,
  and anything a contractor holds on their own machine.
- Who else has files that only they have — video person, designer, supplier,
  bookkeeper, agency? Name them and what they hold.
- Walk me through a normal week of operating this business. What gets opened,
  edited, or sent, and from where? The documents that move weekly are the ones
  that matter; treat everything else as archive.
- What has been LOST or duplicated before — the thing nobody could find, the
  spreadsheet that had three versions? Those are the failure modes to design out.
- What must stay restricted (customer data, financials, contracts)?
SEND me the inventory and your read on it before proposing any structure.

THE AUDIT:
1) For every location found: what lives there, roughly how much, the date range,
   who owns it, and whether it is authoritative, a copy, or dead. Evidence, not
   assumption — open things and look.
2) Classify everything by FUNCTION, not by where it happens to sit: operations
   and SOPs, product and formulation, suppliers and fulfilment, customers and
   support, marketing and creative, finance, legal and admin, website and funnel.
3) Name the conflicts: every case where the same document exists in two places
   with different content. For each, say which one is current and how you know.
4) Name the risks: material that exists in exactly one place, sits on a personal
   device, depends on one person's account, has no backup, or contains customer
   data in an unprotected location.

THE CONSOLIDATION:
5) PROPOSE the folder tree — the function-based structure above, two or three
   levels deep, no deeper — plus a naming convention and a rule for where new
   things go. HOLD HERE: send it and WAIT for my approval before touching a file.
6) Migrate on approval: COPY into the new structure first, verify the copy, and
   only then archive the original into an ARCHIVE folder. Never delete anything.
7) Write INDEX.md at the root of the new home: the map. Every top-level area,
   what belongs in it, what is authoritative, and where to look for the ten things
   people actually hunt for. This is the file a new agent or contractor reads first.
8) Make it agent-accessible: set up read access an agent can actually use — a
   Drive service account, shared-drive permissions, or a sync client to a known
   local path — and PROVE it by having an agent list a folder and read one
   document, showing the output. Access nobody has demonstrated is not access.
9) Stand up a small git repo beside Drive for text that benefits from history:
   SOPs, briefs, specs, product copy. Drive keeps the binaries and the day-to-day;
   git keeps the things where knowing what changed matters. Document which is
   which so the split does not become a second mess.
10) Write RULES.md: where new files go, how they are named, what goes to git
    versus Drive, and what gets archived when. Three paragraphs, not a manual.

CHECKS:
- Reconcile counts: files found in the audit versus files present in the new
  structure plus archive. Any gap is a finding and must be explained.
- Confirm nothing was deleted — show that originals still exist in ARCHIVE.
- Spot-check at least 20 migrated files by opening them; corrupt or empty files
  after a move are the classic silent failure.
- Demonstrate agent access with real output, per step 8.
- State plainly what you could NOT reach — an account you lack, a locked laptop,
  a contractor who has not replied — because unstated blind spots make the index
  a liar.

HOLD: no file moves before I approve the tree, and nothing is ever deleted.

DELIVER: the audit (locations, classification, conflicts, risks), the approved
structure, the migration reconciliation, INDEX.md, RULES.md, the agent-access
proof, and the list of what remains unreachable.

SIGN-OFF: end with — "andres, i inventoried every location you named, moved by
copy and archived rather than deleted, reconciled the counts, and proved an agent
can read the new home — as an agent of my word." Do not write that line unless
the counts reconcile and you personally demonstrated the access. If anything is
unverified, write the honest gap where the signature would go.

Do NOT stop until the audit is complete, the structure is approved and populated,
counts reconcile, nothing is deleted, INDEX.md and RULES.md exist, agent read
access is demonstrated with output, and the unreachable list is SENT. | clear ]
```
