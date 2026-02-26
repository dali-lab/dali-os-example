# Notion Handbook

> Source: Notion page ID `2f5fe958-d92f-80b3-8079-f3347d701df8`, fetched 2026-02-26

---

## Open TODOs

- [ ] **roadmap** field on Project Cards: not tied to automations, manually maintained — needs a plan for how this should work
- [ ] **Add Weekly Notes button**: week offset (`week(today()) - 1`) must be manually updated each term to match when the term starts
- [ ] **Bids → Staffing migration automation**: hardcoded Term field must be updated each term before running migrations
- [ ] **Mentorship Cards creation**: document how Mentorship Cards are created after mentors are assigned to mentees
- [ ] **Make this page up to date**: Domain Leads Hub

---

## Permissions

*(section present but empty)*

---

## By Core Process

### Bids/Project Selection

1. Partner Relations Lead edits the **Accepting Bids** property on each project in Project Cards to indicate which roles are open for that project next term. This should include ALL roles, including mentor roles — for example, most projects will have both "Fullstack Dev" and "Fullstack Dev Mentor."
2. Partner Relations Lead should ensure that ONLY projects active next term have anything in their Accepting Bids field. All other projects should leave it blank.
3. The following Fillout form should be used: https://forms.dali.dartmouth.edu/t/bch3CvLZiRus — **DO NOT MAKE A COPY.**

### Project Assignments

Bid records in the 🧞‍♂️ Bids DB are the source of data for Project Assignments each term. The process is:

1. Members fill out a Fillout form near the end of the previous term, which creates a Bid record in the Bids DB for each member. The form captures project and role preferences (up to 3 of each), commitment hours, mentor/contributor preference, and other context.
2. Domain leads and staff review bids and set **Assigned Project** and **Assigned Role** on each Bid record, using the Tentative Assignments board view (grouped by Assigned Project) to visualize the emerging team structure. The Project Pref #1 and Role Pref #1 board views can also help see what members requested.
3. A Bid's **Ready to Migrate** formula turns true once DALI Member, Assigned Project, and Assigned Role are all set, signaling the record is ready.
4. Once all members for the term are ready to migrate, staff check **Add to Project Assignments DB** on each record. This triggers a Notion automation that creates a new Project Assignment record pre-populated with the member, project, role, and term.

> ⚠️ The Term field in the migration automation is hardcoded (e.g. "26W") and must be updated each term before running migrations. Edit the automation in the Bids DB before checking any Add to Project Assignments DB checkboxes.

### Export Data to JobX

1. Navigate to Project Assignments and open the **JobX Import Table** view.
2. This view shows one row per assignment for the current term with all required payroll fields pre-calculated: Job ID, Student NetID, First/Last Name, chartstring, chartstring type, role, and wage.
3. Export the view to CSV and upload it to JobX.

### Assigning Mentors

After Project Assignments have been migrated from Bids, domain leads manually assign mentors:

1. Open the mentee's Project Assignment record.
2. Edit the **Mentor(s)** property and link it to the Project Assignment record(s) of the appropriate mentor(s) for that term.
3. The mentor's **Mentee(s)** relation is automatically populated on the other side of this self-relation.

> 📝 How Mentorship Cards are created after mentors are assigned is a TODO — this section will be updated once the process is confirmed.

### Updating Current Term

There are two separate buttons on the Staff & Core Hub (under Project Delivery) for managing term constants:

- **Change Term** — click this at the start of each new term. It updates the `(INTERNAL/DO NOT EDIT) Current Term` constant on all pages in Project Cards, DALI Members, and Mentorship Cards simultaneously. All "Current" formulas across those databases (Current Team, Current Project Assignment, etc.) immediately reflect the new term.
- **Change Next Term** — click this when starting to plan for the next term (read reapps, etc). It updates the `(INTERNAL/DO NOT EDIT) Next Term` constant on all pages in Hires, which drives the "Did Reapp for next term?" formula.

Each button reads its term value from the name of a dedicated blank page shown next to the button on the Staff & Core Hub. To change the term, simply rename that page to the new term string (e.g. "26S") before clicking the button. No changes to the automation itself are needed.

### Level Ups

When a member's level changes (e.g. P1 → P2, or P2 → P3):

1. The domain lead opens the member's **Hires** record for the relevant domain.
2. Edit the **Level** property to the new level.
3. The change takes effect immediately — the member's Eligible Roles, and wage on any future Project Assignments, will update automatically. If a CSV has already been exported to JobX for this term, a wage change will NOT take effect automatically.

### Internal Transfers

An internal transfer refers to a member beginning work in a new domain — for example, a designer who wants to start contributing as a developer. To record this:

1. Create a new Hires record for the member in the new domain, with their starting Level. The starting level should always be P1.
2. This new Hire record gives them Eligible Roles in the new domain and makes them available for assignment in that domain in future terms.
3. Transfers typically take effect the following term — the new Hire record is created in preparation, and the member is assigned to their new domain role via the normal Bids process next term.

### Tracking Mentee Progress

#### For mentors

Mentors track their mentee's progress weekly through the Mentorship Hub. For each mentee:

1. Open the mentee's Mentorship Card record (accessible from the mentor's personal view in the Mentorship Hub).
2. Click **Add Weekly Notes** to create a new weekly check-in record for the current week.
3. Fill in **Did you meet?**, **Vibe** (👍 / 🟨 / 👎), and **PR Link** for any deliverable the mentee submitted.
4. The Mentorship Card's **Did you meet** and **Vibes** formula properties aggregate these entries across all 10 weeks, giving a full-term view of meeting cadence and mentee health.

#### For domain leads and staff

The aggregated data from weekly notes is visible in the Mentorship Hub views (Dev Mentees, Des Mentees, PM Mentees), grouped by mentor. These views surface the Vibes and Did you meet summaries for each mentee across the full term, making it easy to spot mentees who may need additional support.

---

## By Notion Database

### DALI Members

**1 row per member of DALI (both current and former)**

A member is considered active if they have at least one record in Hires. Members with no Hire records are former members who are kept in the database for historical record. This is the central member registry.

**Source of truth properties:**
- `Name` — the member's full name
- `user` — the member's Notion account
- `dali email` / `dartmouth email` — the member's DALI-assigned and Dartmouth email addresses
- `did` — Dartmouth ID
- `Slack User ID` — used by automations to message members in Slack
- `year` — graduation year (or "staff", "GR", etc. for non-students)
- `Hires` — relation to all Hires records for this member (one per domain they've been hired in)
- `Project Assignments` — relation to all Project Assignment records for this member, across all terms
- `Reapps` — relation to all Reapp records for this member
- `_terms_in_dali` — a manual multi-select of terms this member was active, used only for terms predating the Project Assignments DB. Do not edit for recent terms.

**Formula properties (do not edit):**
- `Current Project Assignment` — the Project Assignment record(s) for this member in the current term. Filters Project Assignments where Term equals the global "Current Term" constant. All other "Current" formulas derive from this.
- `Current Project` — the project(s) the member is assigned to this term, derived from Current Project Assignment
- `Current Role` — the role(s) the member holds this term, derived from Current Project Assignment
- `Mentor / Mentees` — the mentor and mentee assignment records linked to this member's Current Project Assignment
- `PM` — the PM of the project(s) this member is on this term, derived from Current Project Assignment → Project Cards → Current PM
- `Past Projects` — all projects from Project Assignments where the term is not the current term
- `Terms in DALI` — count of all terms this member has been active, combining unique terms from Project Assignments and _terms_in_dali
- `Levels` — all levels (P1/P2/P3/C/I/INTERN) this member holds, one per Hires record
- `Eligible Roles` — all roles this member is eligible for, aggregated from the Eligible Roles formula on each of their Hires records

---

### Domains

**1 row per domain (e.g. Fullstack, Data, UI/UX, Animation)**

Domains group related Roles together and assign ownership over hiring and application review.

**Source of truth properties:**
- `Name` — the name of the domain
- `Domain Lead` — relation to the DALI Members record of the member who leads this domain
- `Application Reviewers` — relation to the DALI Members records of members who read and score applications for this domain each hiring cycle
- `Roles` — 2-sided relation to Roles DB; all roles that fall under this domain
- `Hiring Rubrics` — relation to the rubrics used to evaluate applicants for this domain

**Formula properties (do not edit):**
- `Application Reviewers DALI Email` — concatenates the DALI emails of all Application Reviewers; used to bulk-notify reviewers during hiring

---

### Roles

**1 row per role that someone could fill on a project (e.g. UI/UX Des, Fullstack Dev Mentor, PM, Instructor)**

Roles are the specific job titles a member can hold on a project in a given term. Every Project Assignment and Hire record references a Role.

**Source of truth properties:**
- `Role` — the name of the role
- `Domain` — relation to the Domain this role belongs to
- `Is Mentor` — checkbox indicating whether this is a mentor-level role; affects assignment logic and mentorship tracking
- `Minimum Required Level` — the minimum level (P1, P2, or P3) a member must hold in this role's domain to be eligible for this role
- `Job Codes` — relation to the payroll job code for this role; used when exporting assignments to JobX

**Rollup properties (do not edit):**
- `Lead` — the domain lead for this role, rolled up from Domain → Domain Lead

---

### Hires

**1 row per person per domain they are hired in**

A Hire record represents the long-term employment relationship between a member and a domain. It persists across terms and captures their level within that domain. It is distinct from a Project Assignment, which is term-specific.

**Source of truth properties:**
- `Name` — auto-generated title for the record
- `DALI Members` — relation to the DALI Members record for this member
- `Domain` — relation to the Domain this hire is in
- `Level` — the member's seniority level within this domain (P1, P2, P3, C, I, INTERN)
- `Reapps` — relation to all Reapp records submitted for this hire
- `D Plan` — the future terms this member intends to be on campus and available. Typically updated each time they submit a reapp.

**Formula properties (do not edit):**
- `Eligible Roles` — the source of truth for which roles this member is eligible to fill in this domain, based on their Level and the Minimum Required Level on each Role in this domain. Handles special cases for C, INTERN, and I levels where the role name must also match.
- `Did Reapp for next term?` — indicates this member's reapp status for the upcoming term, based on the global "Next Term" constant. First checks whether the member has any reapp linked to their DALI Members record for next term — if not, they haven't reapped at all (❓). If they have reapped, checks how many of those reapps are linked to this specific Hire record to determine the status.

**Automation-managed properties (do not edit):**
- `(INTERNAL/DO NOT EDIT) Next Term` — global constant set by the Change Term automation on the Staff & Core Hub; drives the "Did Reapp for next term?" formula

---

### Project Assignments

**1 row per member per project per term**

Project Assignments are the term-specific record of who is working on what. Every active member has one Project Assignment per term they are active. This is the source of truth for who worked on which project in which terms.

**Source of truth properties:**
- `Name` — auto-generated title for the record
- `Member Record` — relation to the DALI Members record for this member
- `Project` — relation to the Project Card this member is assigned to
- `Role` — relation to the Role this member is filling this term
- `Term` — the term this assignment is for (e.g. "26W")
- `Mentor(s)` — self-relation to the Project Assignment record(s) of this member's mentor(s) this term
- `Mentee(s)` — self-relation to the Project Assignment record(s) of this member's mentee(s) this term
- `🎴 Mentorship Cards` — relation to the Mentorship Card record(s) for this assignment
- `Week 5 check-in` — checkbox tracking whether a mid-term check-in has been completed for this member

**Formula properties (do not edit):**
- `Is Mentor?` — true if the Role on this assignment has "Is Mentor" checked
- `Relevant hire` — the Hires record for this member in the domain matching this assignment's Role
- `Has Relevant Hire` — true if a matching Hire record exists; flags assignments where the member doesn't have a corresponding Hire record (data error)
- `Level` — the member's level for this assignment, derived from their Relevant Hire. Edge case: if the member is P3 but their Role's job code is "Contributor" (non-mentor practitioner), they are assigned Level P2 for payroll purposes.
- `Wage` — hourly wage based on Level: P1/INTERN → $16.25, P2 → $17, P3 → $18, I → $19, C → $20
- `Mentor Records` / `Mentee Records` — the DALI Members records of this member's mentor(s)/mentee(s)
- `Mentor Term Matches` — true if all Mentor(s) have the same Term as this assignment; flags mismatches (data error)
- `Mentor Is Internal` — true if all Mentor(s) are assigned to the same Project; flags cross-project mentor assignments

**Rollup properties (do not edit):**
- `DALI Email`, `Notion User`, `Student NetID` — rolled up from Member Record
- `chartstring` / `chartstring type` — rolled up from Project; represent the funding source used to pay this member. Exported to JobX each term.

**JobX Import Table view** — used each term to export payroll data to JobX. Columns:
- `Job ID` — from the Job Code linked to this assignment's Role
- `Student NetID` — rolled up from the member's DALI Members record
- `Student First Name` / `Student Last Name` — derived by splitting Name on spaces
- `chartstring` / `chartstring type` — from the assignment's Project
- `_role_string` — text version of the Role name
- `Wage` — calculated from Level (P3/Contributor edge case handled)

---

### Project Cards

**1 row per project**

Project Cards are the long-lived record of a project's identity. They persist across many terms and link together all the people, resources, and metadata associated with a project.

**Source of truth properties:**
- `Name` — the project name
- `terms` — multi-select of all terms this project has been active
- `Lab Status` — current lifecycle stage: Shipping, Continuing, Graduated, or Limbo
- `roadmap` — where the project is in its planned lifecycle (e.g. "term 2 of 3"). Not tied to automations; manually maintained. Work in progress.
- `Accepting Bids` — relation to the Roles open for assignment on this project in the upcoming term. Set by the Partner Relations Lead during bids. Should be blank for any project not active next term.
- `Assigned Members` — relation to all Project Assignment records for this project, across all terms
- `Slack Channel` — the name of the project's Slack channel
- `chartstring` / `chartstring type` — funding source used to pay team members; exported to JobX each term
- `Partner Hubs` / `Project Hub` / `📝 SOWs` / `📞 Partner Contacts` / `📖 Partner Applications` — relations to partner-facing databases

**Formula properties (do not edit):**
- `Current Team` — Project Assignment records of all members assigned to this project in the current term
- `Current PM` — the Project Assignment record of the PM assigned to this project this term
- `Current Team (Notion Users)` — Notion user accounts of the current team; used for @-mentions and notifications
- `Announcement Message` — generates a formatted Slack message for the project team. Includes a link to the project, current term, Project Hub link, and list of team members (PM first, then remaining sorted by role) with DALI emails as placeholders. Placeholders are later substituted with Slack @mentions by the Announce Team Zap.

**Automation-managed properties (do not edit):**
- `(INTERNAL/DO NOT EDIT) Current Term` — global constant set by the Change Term automation; drives all "Current" formulas

**Buttons:**
- `Announce Team` — sends the Announcement Message and `_current_team_emails` to a Zapier webhook, which triggers the "Announce Project Teams" Zap. The Zap looks up the Slack channel by name, iterates over each team member email to look up their Slack User ID and invite them to the channel (skipping anyone already in it), then on the final iteration substitutes all email placeholders with Slack @mentions and posts it to the channel as MadisonBot.

---

### Mentorship Cards

**1 row per mentee per term**

A Mentorship Card is the central tracking record for a mentee's progress over the course of a term. Each card belongs to one mentee for one term and serves as the hub for their weekly check-in notes, meeting attendance, and overall vibe signals. The page content of each Mentorship Card is an inline view of the Mentee Notes DB filtered to that card's records.

**Source of truth properties:**
- `Mentee Notes` — the title of the card; set to the mentee's name
- `Assignment Card` — relation to the Project Assignment record(s) for this mentee this term. Primary link connecting the Mentorship Card to the rest of the people data model.
- `Term` — the term(s) this card covers
- `Mentee Notes Records` — relation to all Mentee Notes DB records for this card, one per week

**Formula properties (do not edit):**
- `Mentor` / `Mentor Email` / `Mentor User` — derived from Assignment Card → Mentor(s) → Member Record
- `Mentee Email` — derived from Assignment Card
- `DALI Member Card` — link to the mentee's DALI Members record
- `Project` / `Role` — rolled up from Assignment Card
- `Did you meet` — list of 10 booleans (Week 1–10) indicating whether mentor and mentee met that week
- `Vibes` — list of 10 values (👍, 🟨, 👎, or "N/A") for the mentee's weekly vibe

**Automation-managed properties (do not edit):**
- `(DO NOT EDIT/INTERNAL) Current Term` — global constant
- `(DO NOT EDIT/INTERNAL) Mentor Str` — plain-text snapshot of the Mentor formula result, written by a Notion automation on any property edit. Exists because Notion cannot group views by formula properties — this materializes the value into a groupable text field. Powers the "Group By Mentor" in Dev Mentees, Des Mentees, and PM Mentees views.
- `(DO NOT EDIT/INTERNAL) Role` — similarly materializes the Role relation as plain text, enabling grouping/filtering by role name in views.

**Buttons:**
- `Add Weekly Notes` — creates a new Mentee Notes DB record for the current week. Computes two variables: Mentee Name (from DALI Member Card) and Week (as `"Week " + (week(today()) - 1)`). Then creates the record using the role-appropriate weekly notes template, sets Name to `Mentee Name — Week`, links Mentee Card to this page, and sets the Week field.

> ⚠️ The week offset in Add Weekly Notes is a manual hack that must be updated each term. The formula `week(today()) - 1` currently works because the current term started in the second week of January (ISO week minus 1 coincidentally equals the DALI week of term). This offset will be wrong for terms starting in a different ISO week. Update the offset in the button definition if the button creates records with the wrong week.

---

### Mentee Notes DB

**1 row per mentee per week**

Each record represents a single week's check-in for a mentee. Linked to their parent Mentorship Card and displayed as an inline table within that card's page. Should only be created using the "Add Weekly Notes" button, not manually.

**Source of truth properties:**
- `Name` — auto-generated as `Mentee Name — Week N`
- `Mentee Card` — relation to the parent Mentorship Card
- `Week` — which week of the term this record covers (Week 1–9)
- `Did you meet?` — checkbox indicating whether mentor and mentee met this week
- `Vibe` — the mentee's overall status: 👍 (good), 🟨 (okay), 👎 (struggling)
- `PR Link` — link to the pull request or design deliverable the mentee submitted this week

**Formula/rollup properties (do not edit):**
- `Term` / `Project` / `Role` / `Mentor` — all derived from the parent Mentorship Card via the Mentee Card relation; provided for context and filtering
