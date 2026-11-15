# Staff workspace access

In Access control → MSP members, use Workspace access to choose **Assigned
organizations only** for a staff member. Confirm the change, then use **Staff
assignments** to assign that member to each permitted organization.

The member can open only those assigned organizations, with actions determined
by their role. The MSP workspace is unavailable. Selecting Read-only alone does
not make a member organization-only. Organizations open to all authorized staff
still require an assignment for a member with this restriction.

Existing memberships keep All authorized workspaces after upgrade. New staff
invitations can select either scope; assign organizations after acceptance.
A member with no assignments sees the workspace chooser with no available
organizations. The installation owner retains access to all workspaces.

This access model is included in TekDocs 1.0.0. Production availability depends
on the deployed release.

Retained asset supplier identity: core.0195 allows read-only supplier anchors referenced by active assets in the selected workspace. It does not authorize the supplier workspace or writes to supplier identity. This prevents an inaccessible supplier-name join from hiding an otherwise authorized asset.
