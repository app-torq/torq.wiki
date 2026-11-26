# Roles and permissions

Several people can share one garage without everyone being able to change or see everything. Administrators decide per role what its users may change, whether they see every vehicle or only the vehicles assigned to them, and what they see on a vehicle. Available since v1.11.0; hiding parts of a vehicle since v1.13.0.

## Roles

Every user has exactly one role. torq comes with three:

| Role | May |
|---|---|
| **Administrator** | Everything, including users, roles, webhooks and instance settings. Can't be changed. |
| **Member** | Everything members could do before roles existed: add and change vehicles, service entries, reminders and projects, manage categories, priorities and tags. Only the online catalog update stays with administrators. |
| **Viewer** | See everything, change nothing. |

Member and Viewer can be renamed and changed, but not deleted. **Settings → Roles → Add role** creates your own: a name, an optional description, which vehicles its users see and what they may do.

After an update from an older version, administrators have the Administrator role and members the Member role, so nothing changes until you set up roles.

## What a role sees

On every vehicle they see, users see everything their role's **Sees** permissions allow. Untick one to hide it:

- **See the Service Logbook**
- **See self-repair projects**
- **See reminders**
- **See reports and the vehicle history** (the cost report and the vehicle's history tab)
- **See costs**: prices, totals, cost types and the cost report
- **See notes**: notes on service entries and the procedure notes of projects
- **See attachments**: photos and files of service entries, spec entries and projects (the vehicle photo stays visible)
- **See VIN and license plate**

A hidden area disappears from the menu, the vehicle tabs and the dashboard; opening it by its address shows "You don't have permission to do this." Hidden details aren't shown anywhere: not on screen, in exports and printouts, in search results or through the [API](API-and-Apps). The server leaves them out; the app doesn't just hide them.

**Changing needs seeing.** A role can't change an area it doesn't see: ticking **Add and edit service entries** also ticks **See the Service Logbook**, and unticking a "see" permission unticks the changes that belong to it.

**Editing keeps what's hidden.** Someone who doesn't see costs or notes can still edit a service entry or project if their role allows it. The prices and notes already stored stay as they were; new entries are saved without them.

Every role from before v1.13.0 and every new role sees everything until you untick something. Administrators always see everything.

Example: a **Customer** role without **See costs** and **See notes**, so a shop's customers see what was done on their car but not what the parts cost or the shop's notes.

## What a role can allow

The permissions below are about changes.

**Per vehicle** (on the vehicles the user may edit):

- Edit vehicles (profile, odometer and hours, hour meters, photo, archive)
- Delete vehicles
- Edit the spec sheet
- Add and edit service entries
- Delete service entries
- Manage reminders
- Add and edit projects (including parts, status, photos and new tags)
- Delete projects
- Manage the [public link](Public-Vehicle-Links) (including costs, VIN or license plate only when the role sees them)
- Export and print the history

Photos and files follow what they belong to: a service entry's photos need "Add and edit service entries", a project's "Add and edit projects".

**For the whole garage:**

- Add vehicles
- Manage service categories
- Manage project priorities and tags
- Update the vehicle catalog online

Users, roles, vehicle access, webhooks and the instance settings always stay with administrators; no role can be given them.

## Vehicles a user sees

A role either sees **all vehicles** or only **assigned vehicles**. For users whose role uses assigned vehicles, open **Settings → Users** and click the number of vehicles next to the user. For each vehicle choose:

- **None**: the user doesn't see it.
- **View**: the user sees the vehicle and everything their role sees about it, but can't change anything on it.
- **Edit**: the role's per-vehicle permissions apply.

A vehicle the user adds themselves is assigned to them with **Edit**.

Vehicles a user can't see don't show up anywhere: not in the vehicle list, the dashboard, reminders, the service logbook, projects, costs or tag suggestions. Opening one by its address shows "not found", as if it didn't exist.

Administrators see who has access to a vehicle on its **Overview**, in the **Access** card.

## Good to know

- Changes to a role, a user's role or their vehicles take effect right away; nobody has to sign in again.
- torq hides the buttons and settings a user can't use. The server checks every change anyway, also for the [API](API-and-Apps).
- Service categories and project priorities are shared by the whole garage, so everyone sees their names. Tags only show up where they're used on a vehicle the user can see.
- [Notifications](Notifications-and-Webhooks) are set up by administrators and still cover all vehicles.
- Deleting a role asks which role its users move to.
- At least one active administrator always remains: the last one can't be given another role, disabled or deleted.
- A role can also require [two-factor sign-in](Two-Factor-Sign-In) for its users.
- In the demo, roles and vehicle access can't be changed.
