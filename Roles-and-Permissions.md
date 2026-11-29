# Roles and permissions

> **Available since:** v1.11.0 · **Hiding vehicle parts:** v1.13.0 · **Users sharing own vehicles:** v1.14.0

Several people can share one garage without everyone being able to change or see everything. Administrators decide per role what its users may change, whether they see every vehicle or only the vehicles assigned to them, and what they see on a vehicle.

```mermaid
flowchart TD
    U["User signs in"] --> R{"Role vehicle scope"}
    R -->|"All vehicles"| S["Apply role 'Sees' & edit permissions"]
    R -->|"Assigned vehicles"| A["Check admin assignments\n+ vehicles shared by owners"]
    A -->|"None"| H["Hidden everywhere\n(404 / omitted)"]
    A -->|"View"| V["Read-only + role 'Sees'"]
    A -->|"Edit"| S
```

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

| Permission | What it hides when unticked |
|---|---|
| **See the Service Logbook** | Service Logbook menu, tab, and entries |
| **See self-repair projects** | Repair projects board, list, and entries |
| **See accessories** | The [Accessories](Accessories) tab and entries |
| **See reminders** | Reminders tab, dashboard due items, and reminder emails |
| **See reports and the vehicle history** | The cost report and the vehicle's history tab |
| **See costs** | Prices, totals, cost types, and the cost report |
| **See notes** | Notes on service entries and accessories, and the procedure notes of projects |
| **See attachments** | Photos and files of service entries, spec entries, projects and accessories (the vehicle photo stays visible) |
| **See VIN and license plate** | VIN and license plate across screens, exports, and emails |

A hidden area disappears from the menu, the vehicle tabs and the dashboard; opening it by its address shows "You don't have permission to do this." Hidden details aren't shown anywhere: not on screen, in exports and printouts, in search results or through the [API](API-and-Apps). The server leaves them out; the app doesn't just hide them.

> [!NOTE]
> - **Changing needs seeing:** a role can't change an area it doesn't see. Ticking **Add and edit service entries** also ticks **See the Service Logbook**, and unticking a "see" permission unticks the changes that belong to it.
> - **Editing keeps what's hidden:** someone who doesn't see costs or notes can still edit a service entry or project if their role allows it. The prices and notes already stored stay as they were; new entries are saved without them.
> - Every role from before v1.13.0 and every new role sees everything until you untick something. Administrators always see everything.

> [!TIP]
> **Example:** A **Customer** role without **See costs** and **See notes**, so a shop's customers see what was done on their car but not what the parts cost or the shop's notes.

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
- Add and edit accessories (including their documents and photos)
- Delete accessories
- Manage the [public link](Public-Vehicle-Links) (including costs, VIN or license plate only when the role sees them)
- Share own vehicles with other users (see [below](#users-share-their-own-vehicles))
- Export and print the history

Photos and files follow what they belong to: a service entry's photos need "Add and edit service entries", a project's "Add and edit projects", an accessory's "Add and edit accessories".

The accessory permissions came with v1.16.0; the update gave them to every role exactly where it had the matching service logbook permission.

**For the whole garage:**

- Add vehicles
- Manage service categories
- Manage project priorities and tags
- Update the vehicle catalog online

Users, roles, webhooks and the instance settings always stay with administrators; no role can be given them. Vehicle access too, except that a role can let its users [share their own vehicles](#users-share-their-own-vehicles).

## Vehicles a user sees

A role either sees **all vehicles** or only **assigned vehicles**. For users whose role uses assigned vehicles, open **Settings → Users** and click the number of vehicles next to the user. For each vehicle choose:

| Level | Effect |
|---|---|
| **None** | The user doesn't see it. |
| **View** | The user sees the vehicle and everything their role sees about it, but can't change anything on it. |
| **Edit** | The role's per-vehicle permissions apply. |

A vehicle the user adds themselves is assigned to them with **Edit**.

Vehicles a user can't see don't show up anywhere: not in the vehicle list, the dashboard, reminders, the service logbook, projects, costs or tag suggestions. Opening one by its address shows "not found", as if it didn't exist.

Administrators see who has access to a vehicle on its **Overview**, in the **Access** card, including who shared it with whom.

## Users share their own vehicles

With the permission **Share own vehicles**, users can give other users access to their vehicles themselves, e.g. to a partner who also drives the car or a workshop on the same instance, and take it back. No role has it after the update; tick it for the roles that should.

On the vehicle's **Overview**, the **Shared with** card lists who the user shared it with. To share, type the other user's exact **username**, choose **View** or **Edit** and click **Share**. The level can be changed and the share taken back at any time; it applies immediately. The other person sees "Shared with you by …" on the vehicle.

- **What can be shared:** vehicles the user has with **Edit** from an administrator or added themselves. A vehicle someone else shared with them can't be shared further. Roles that see all vehicles can share any vehicle if they also may change vehicles.
- **Who can receive it:** active users whose role uses assigned vehicles; everyone else already sees every vehicle.
- **No names are revealed:** there is no list of users to pick from. If a vehicle can't be shared with a name (unknown, an administrator, someone who already has access, …), the message is always the same, and many failed attempts in a row are slowed down. Ask the other person for their username.
- **Their role still counts:** **Edit** only adds the vehicle. What the other person may change and see is decided by their own role.
- **Shares follow the sharer:** they end when the sharer loses **Edit** on the vehicle or their account is deleted. If the sharer's role loses the permission or the account is disabled, the shares stay; the sharer can still take them back.
- **Administrators** see "shared by …" in the **Access** card and in **Settings → Users** and can change or remove every share. A share they change becomes their own assignment; saving the vehicle list without touching it keeps it as it was.

> [!TIP]
> **Example:** A shop gives its **Customer** role **Share own vehicles**, so a customer can add their partner (role **Family**, view only) to their car without asking the shop.

## Good to know

- Changes to a role, a user's role or their vehicles take effect right away; nobody has to sign in again.
- torq hides the buttons and settings a user can't use. The server checks every change anyway, also for the [API](API-and-Apps).
- Service categories and project priorities are shared by the whole garage, so everyone sees their names. Tags only show up where they're used on a vehicle the user can see.
- [Notifications](Notifications-and-Webhooks) are set up by administrators and still cover all vehicles.
- Deleting a role asks which role its users move to.
- At least one active administrator always remains: the last one can't be given another role, disabled or deleted.
- A role can also require [two-factor sign-in](Two-Factor-Sign-In) for its users.
- In the demo, roles and vehicle access can't be changed, and vehicles can't be shared.

---
**Related:** [Two-factor sign-in and passkeys](Two-Factor-Sign-In) · [Public vehicle links](Public-Vehicle-Links) · [API and apps](API-and-Apps)
