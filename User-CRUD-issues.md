---
name: User CRUD issues
overview: File a series of GitHub issues for the users CRUD page in this app and for the matching API rules in experiment_api. No application code in this step.
todos:
  - id: api-issues
    content: "Create API issues #0011 through #0016 on experiment_api with the rules and dependency links"
    status: completed
  - id: web-issues
    content: Create the four web issues on experiment_web_react and link them to the API issues
    status: completed
isProject: false
---

# User CRUD issues

File issues only. Do not implement the page or the API in this step.

Repos: [experiment_web_react](https://github.com/markoilicni/experiment_web_react) and [experiment_api](https://github.com/markoilicni/experiment_api). API titles keep the existing `#0011 - ...` style. Web titles stay plain, like the current issues. Label each `enhancement`. Link dependencies in the body. The open pagination issue [experiment_api#10](https://github.com/markoilicni/experiment_api/issues/10) stays as it is; the new read-access issue notes that pagination must allow every role, not only `SUPER` and `MANAGER`.

Current API: `User` has `managerId` only. List and get allow `SUPER` and `MANAGER`. Create, update, and delete allow `SUPER`. Filters are exact `role` and `managerId`. There is no PDP, active flag, tree filter, name search, or temporary password. The web app has login and the shared data view, and no users route.

PDP plan and CV are out of this series. Email or phone password reset is out of this series.

## Rules the issues must state

- Every role may view basic user fields: username, name, email, phone, address, role, manager, PDP, active.
- The list uses the data view with server filters, server sort, and server paging. The view’s page index is zero-based. [experiment_api#10](https://github.com/markoilicni/experiment_api/issues/10) is one-based, so the page adds one when it calls the API.
- Filters: name, role, manager tree, PDP, and active. A manager tree is that manager’s direct reports plus everyone further down, not the manager. The existing exact `managerId` filter stays.
- A manager’s list opens on their own tree. A PDP’s list opens on their own PDP. Both can clear or change those filters. Super and `USER` open with neither set.
- Inactive users cannot log in. The list shows active users unless a super user asks for inactive ones. A manager may mark a user in their tree inactive, and cannot mark them active. Only a super user can see inactive users and mark them active.
- Before a manager becomes inactive, all of their direct reports move to one other active manager who is outside that tree. People further down stay under those reports. Before a PDP becomes inactive, each assigned user moves to another active PDP with the same manager, or is left with no PDP. Nobody to move means no replacement is asked. Super follows the same transfer. Reactivating does not move anyone back.
- A manager may create `USER` and `PDP`. The new user’s manager is the creator and is not editable. PDP assignment is optional. A `USER` must have a manager. A `PDP` must have a manager and must not have a PDP of their own. A set PDP must be a `PDP` who shares that user’s manager. A manager’s edit of someone in their tree is name, email, phone, and address, plus inactive. They cannot change role, manager, PDP, or password, and they cannot delete.
- A PDP may edit only their own name, email, phone, and address. They cannot change active, role, manager, PDP, or delete.
- A `USER` may view only.
- A super user may do every operation, including delete.
- Create generates a password and the page shows it once. While it is still temporary, a super user can open it again and share it outside the app. Login then asks for a new password and a confirmation. After that, only that user can change it, and the temporary value is no longer readable. A forgotten password is handled outside the app. Only a super user can issue a new temporary password, which behaves like the first one.

```mermaid
flowchart TD
  listIssue[API read filters and roles]
  modelIssue[API PDP and active]
  passwordIssue[API temporary password]
  webList[Web users list]
  webCreate[Web create user]
  webEdit[Web edit and inactive]
  webPassword[Web password screens]
  modelIssue --> listIssue
  listIssue --> webList
  passwordIssue --> webCreate
  passwordIssue --> webPassword
  modelIssue --> webEdit
  listIssue --> webEdit
```



## API issues

Create these on `markoilicni/experiment_api`, in order:

- **#0011 - Add a PDP on the user.** Optional `pdpId`. Validation: a `USER` has a required manager and an optional PDP; a `PDP` has a required manager and no PDP; `MANAGER` and `SUPER` have no PDP. A set PDP has role `PDP` and the same `managerId` as the user. Return `pdpId` on the user. Query `pdpId`, plus a no-PDP filter for users with an empty PDP.
- **#0012 - Add an active flag and block inactive login.** `active` defaults to true. List and get return only active users unless the caller is `SUPER` and asks for inactive. `active=false` rejects login. Only `SUPER` may set `active` back to true.
- **#0013 - Transfer people before a manager or PDP becomes inactive.** Blocked by #0012. State the one-manager move for direct reports, the PDP move-or-clear choice, and the empty case. The replacement manager must be active and outside the tree being closed.
- **#0014 - Filter users by manager tree and name.** Add `managerTreeId` for the recursive tree, without removing exact `managerId`. Add a case-insensitive `name` contains filter. `role` already exists.
- **#0015 - Open user reads and enforce who may write.** Blocked by #0011, #0012, and #0013. List and get: `SUPER`, `MANAGER`, `PDP`, `USER`. Create: `SUPER` for any role; `MANAGER` for `USER` or `PDP` only, with `managerId` forced to the caller. Update: field limits above, tree check for a manager, self check for a PDP. Delete: `SUPER` only. Note on #10 that paging must use these roles.
- **#0016 - Temporary passwords.** Generate on create and return it once. Store it so `SUPER` can read it only while the user still must change it. Login reports that flag. The signed-in user sets a new password and confirmation, then the temporary value is discarded. `SUPER` may issue a replacement temporary password. No mail or phone reset, and no in-app forgot request.

## Web issues

Create these on `markoilicni/experiment_web_react`:

- **Users list.** Route and nav link for every signed-in role. Data view in server mode for filters, sort, and paging, using the API issues above and #10. Defaults: a manager’s tree, a PDP’s own PDP, active users for everyone. The active filter is shown only to a super user. View shows basic fields. `USER` has no create, edit, or delete.
- **Create user.** Super and manager only. Manager’s form locks the manager to themselves and offers `USER` or `PDP`, with an optional PDP list limited to people who share that manager. No password field. After save, show the generated password once. Blocked by the web list issue and API #0015 and #0016.
- **Edit user and mark inactive.** Super edits and may delete or reactivate. A manager edits name, email, phone, and address for users in their tree, and may mark inactive through the transfer step. A PDP edits only their own contact fields. Blocked by the list issue and API #0013 and #0015.
- **Temporary password screens.** After login, a user who must change their password sees a new-password and confirm screen before the rest of the app. A super user can reveal the current temporary password and can issue a new one. Blocked by API #0016.

