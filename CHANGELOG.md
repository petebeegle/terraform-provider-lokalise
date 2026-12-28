## 0.2.1 (December 28, 2026)

BUG FIXES:

* `resource/lokalise_team_user_group`: keep `group_id` known when the group is updated in place. It was planned as unknown, so members and project assignments that reference it were replaced.

## 0.2.0 (December 28, 2026)

ENHANCEMENTS:

* `resource/lokalise_team_user_group`: add `is_reviewer` and `is_admin`. Both were always sent as `false`, so a Review permission set in the UI was removed on update.
* `resource/lokalise_team_user_group`: add read-only `members`, `projects`, `created_at` and `created_at_timestamp`.

## 0.1.0 (October 30, 2026)

FEATURES:

* **New Resource:** `lokalise_project`
* **New Resource:** `lokalise_project_language`
* **New Resource:** `lokalise_team_user_group`
* **New Resource:** `lokalise_team_user_group_member`
* **New Resource:** `lokalise_team_user_group_project`
* **New Data Source:** `lokalise_permission_template`
* **New Data Source:** `lokalise_team_user`
