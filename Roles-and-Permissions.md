# Roles and permissions

Several people can share one garage without everyone being able to change or see everything. Administrators decide per role what its users may change and whether they see every vehicle or only the vehicles assigned to them. Available since v1.11.0.

## Roles

Every user has exactly one role. torq comes with three:

| Role | May |
|---|---|
| **Administrator** | Everything, including users, roles, webhooks and instance settings. Can't be changed. |
| **Member** | Everything members could do before roles existed: add and change vehicles, service entries, reminders and projects, manage categories, priorities and tags. Only the online catalog update stays with administrators. |
| **Viewer** | Look at everything, change nothing. |

Member and Viewer can be renamed and changed, but not deleted. **Settings → Roles → Add role** creates your own: a name, an optional description, which vehicles its users see and what they may do.

After an update from an older version, administrators have the Administrator role and members the Member role, so nothing changes until you set up roles.

## What a role can allow

Viewing is always allowed for the vehicles a user sees. The permissions are about changes.

**Per vehicle** (on the vehicles the user may edit):

- Edit vehicles (profile, odometer and hours, hour meters, photo, archive)
- Delete vehicles
- Edit the spec sheet
- Add and edit service entries
- Delete service entries
- Manage reminders
- Add and edit projects (including parts, status, photos and new tags)
- Delete projects
- Manage the [public link](Public-Vehicle-Links)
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
- **View**: the user sees the vehicle and everything about it, but can't change anything on it.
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
